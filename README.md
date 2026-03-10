# ACM Gatekeeper Policies

Ce dépôt contient les politiques Gatekeeper déployées via Red Hat Advanced Cluster Management (RHACM) pour la gestion et la gouvernance des clusters OpenShift.

## Vue d'ensemble

Ce projet regroupe 4 règles Gatekeeper principales pour assurer la conformité, la sécurité et la bonne configuration des ressources Kubernetes sur les clusters managés.

## Les 4 Règles

### 1. Forbid Control Plane and ETCD Tolerations

**Emplacement**: `master-tolerations-pods/`

**Description**: Interdit l'utilisation des tolerations `controlplane` et `etcd` sur les Pods et workloads utilisateurs.

**Type**: Validation (ConstraintTemplate)

**ConstraintTemplate**: `K8sForbiddenTolerations`

**Comportement**:
- Bloque la création ou modification de Pods avec des tolerations interdites
- S'applique aux Pods directs et aux workloads (Deployment, StatefulSet, DaemonSet, Job, CronJob)
- Liste configurable de clés de toleration interdites (controlplane, etcd, master, infra)

**Objectif**: Empêcher les workloads utilisateurs de s'exécuter sur les nœuds de control plane ou ETCD, préservant ainsi la stabilité et les performances des composants critiques du cluster.

**Exemple de configuration**:
```yaml
spec:
  parameters:
    forbiddenKeys:
      - "node-role.kubernetes.io/control-plane"
      - "node-role.kubernetes.io/master"
      - "node-role.kubernetes.io/etcd"
```

---

### 2. Append ProjectID Label to Pods

**Emplacement**: `assign-projectid-label/`

**Description**: Ajoute automatiquement le label `projectId` aux Pods en fonction du label présent sur leur namespace.

**Type**: Mutation (AssignMetadata)

**Comportement**:
- Détecte les namespaces ayant un label `projectId`
- Crée automatiquement une mutation Gatekeeper pour propager ce label à tous les Pods du namespace
- S'applique uniquement aux ressources de type Pod
- Permet de standardiser l'étiquetage des ressources à travers tous les namespaces

**Objectif**: Traçabilité et facturation par projet, regroupement des ressources par identifiant projet, faciliter l'analyse des coûts et des usages.

---

### 3. FORBID PDB with minAvailable = Replica Number or maxUnavailable = 0

**Emplacement**: `pdb-validation/`

**Description**: Interdit les configurations de PodDisruptionBudget qui bloqueraient les opérations de maintenance ou les évictions volontaires.

**Type**: Validation (ConstraintTemplate)

**ConstraintTemplate**: `K8sPodDisruptionBudget`

**Comportement**:
- **Interdit `maxUnavailable: 0`** : aucun pod ne peut être évacué, bloque les drains de nœuds
- **Interdit `minAvailable >= replicas`** : équivaut à maxUnavailable=0, empêche toute éviction
- Empêche l'utilisation de PDB avec 1 seul replica (inutile et dangereux)
- Validation bidirectionnelle (PDB → Deployment et Deployment → PDB)
- Supporte Deployments et StatefulSets

**Objectif**: Garantir que les PDB permettent les opérations de maintenance (rolling updates, node drains) tout en maintenant la haute disponibilité. Un PDB trop restrictif peut bloquer les opérations de plateforme.

**Exemples de violations détectées**:
- PDB avec `maxUnavailable: 0`
- Deployment avec 3 replicas et PDB avec `minAvailable: 3` (ou plus)
- PDB ciblant un Deployment à 1 replica
- PDB avec `minAvailable: "100%"`

---

### 4. Ensure Default Network Policies are Untouchable

**Emplacement**: `protected-network-policies/`

**Description**: Protège les NetworkPolicies par défaut contre toute modification ou suppression, tout en permettant la création de nouvelles politiques.

**Type**: Validation (ConstraintTemplate)

**ConstraintTemplate**: `K8sProtectedNetworkPolicies`

**Comportement**:
- **Empêche la modification** des NetworkPolicies marquées avec le label `protected: true`
- **Bloque la suppression** du label de protection sur les NetworkPolicies existantes
- **Empêche l'écrasement** : interdit la création d'une nouvelle NetworkPolicy portant le même nom qu'une NetworkPolicy protégée existante
- **Permet la création** de nouvelles NetworkPolicies avec des noms différents

**Objectif**: Protéger les politiques réseau par défaut ou imposées par la plateforme (isolation réseau, politiques de sécurité, conformité), tout en laissant la flexibilité aux équipes de créer leurs propres politiques additionnelles.

**Configuration par défaut**:
```yaml
spec:
  parameters:
    protectedLabel: "protected"
    protectedValue: "true"
```

**Cas d'usage**:
- Isolation réseau par défaut (deny-all)
- Politiques de sécurité imposées par la plateforme
- Conformité réglementaire (PCI-DSS, HIPAA)

---

## Structure du dépôt

```
.
├── _global/
│   ├── gatekeeper-config.yaml           # Configuration globale de Gatekeeper
│   └── managedclustersetbinding.yaml    # Binding pour les ManagedClusterSets
│
├── assign-projectid-label/
│   └── policies/
│       ├── templates/assign-projectid-label.yaml
│       ├── placement/placement-all-openshift.yaml
│       ├── policy-generator-config.yaml
│       └── kustomization.yaml
│
├── master-tolerations-pods/
│   ├── gatekeeper/
│   │   ├── template.yaml                # ConstraintTemplate
│   │   ├── constraint.yaml              # Constraint
│   │   └── samples/
│   └── policies/                        # Politiques ACM
│
├── pdb-validation/
│   ├── gatekeeper/
│   │   ├── template.yaml
│   │   ├── constraint.yaml
│   │   └── samples/
│   └── policies/
│
└── protected-network-policies/
    ├── gatekeeper/
    │   ├── template.yaml
    │   ├── constraint.yaml
    │   └── samples/
    └── policies/
```

## Déploiement

### Prérequis

- Red Hat Advanced Cluster Management (RHACM) installé sur le hub cluster
- Gatekeeper Operator déployé sur les managed clusters
- Accès au hub cluster avec les permissions appropriées
- **Kustomize** installé avec le support des plugins alpha
- **ACM Policy Generator plugin** pour Kustomize ([installation](https://github.com/open-cluster-management-io/policy-generator-plugin))

### Étape 1 : Appliquer la configuration globale (OBLIGATOIRE)

**Avant toute autre chose**, il est impératif d'appliquer le répertoire `_global/` qui contient la configuration globale nécessaire :

```bash
# Sur le hub cluster
kubectl apply -f _global/managedclustersetbinding.yaml
```

**Sur chaque managed cluster** (ou via une politique ACM), appliquer la configuration Gatekeeper :

```bash
# Sur les managed clusters
kubectl apply -f _global/gatekeeper-config.yaml
```

#### Contenu de `_global/`

- **`gatekeeper-config.yaml`** : Configure Gatekeeper pour synchroniser les ressources dans son cache OPA
  - PodDisruptionBudget (pour la règle `pdb-validation`)
  - Deployment, StatefulSet, ReplicaSet (pour la règle `pdb-validation`)
  - NetworkPolicy (pour la règle `protected-network-policies`)

  **⚠️ IMPORTANT** : Sans cette configuration, les règles qui utilisent `data.inventory` (PDB validation et Protected NetworkPolicies) ne fonctionneront pas correctement.

- **`managedclustersetbinding.yaml`** : Configure le binding ACM pour le namespace `acm-policies` et le clusterset `default`

### Étape 2 : Déploiement des politiques via ACM

Les politiques sont déployées via le **ACM Policy Generator**, qui utilise Kustomize avec le plugin alpha.

#### Génération des politiques

Chaque répertoire de politique contient :
1. `policy-generator-config.yaml` : Configuration du générateur de politiques
2. `placement/placement-all-openshift.yaml` : Définit les clusters cibles
3. `templates/` : Templates de politiques
4. `kustomization.yaml` : Configuration Kustomize

Pour générer les politiques, utiliser Kustomize avec le plugin PolicyGenerator :

```bash
# Générer les politiques pour chaque règle
cd assign-projectid-label/policies
kustomize build --enable-alpha-plugins . > generated-policies.yaml

cd ../../master-tolerations-pods/policies
kustomize build --enable-alpha-plugins . > generated-policies.yaml

#cd ../../pdb-validation/policies
#kustomize build --enable-alpha-plugins . > generated-policies.yaml

#cd ../../protected-network-policies/policies
#kustomize build --enable-alpha-plugins . > generated-policies.yaml
```

**Note** : Le flag `--enable-alpha-plugins` est nécessaire pour activer le PolicyGenerator.

#### Application des politiques générées

Une fois les politiques générées, les appliquer sur le hub cluster :

```bash
# Appliquer les politiques générées
kubectl apply -f assign-projectid-label/policies/generated-policies.yaml
kubectl apply -f master-tolerations-pods/policies/generated-policies.yaml
#kubectl apply -f pdb-validation/policies/generated-policies.yaml
#kubectl apply -f protected-network-policies/policies/generated-policies.yaml
```

### Déploiement direct des ConstraintTemplates

Pour tester les ConstraintTemplates directement sur un cluster :

```bash
# 1. S'assurer que la config Gatekeeper est appliquée
kubectl apply -f _global/gatekeeper-config.yaml

# 2. Déployer un ConstraintTemplate
kubectl apply -f <policy-name>/gatekeeper/template.yaml

# 3. Déployer la Constraint associée
kubectl apply -f <policy-name>/gatekeeper/constraint.yaml
```

## Test et validation

Chaque politique contient des exemples dans le répertoire `samples/` permettant de tester les violations.

Exemple pour tester la validation PDB :
```bash
kubectl apply -f pdb-validation/gatekeeper/samples/pdb-maxunavailable-zero.yaml
```

## Configuration

### Policy Generator

Les politiques ACM utilisent le Policy Generator pour générer les manifestes. Configuration commune :

- **remediationAction**: `enforce` ou `inform`
- **severity**: `low`, `medium`, `high`, `critical`
- **complianceType**: `musthave`, `mustnothave`, `mustonlyhave`

### Placements

Les placements utilisent des `ManagedClusterSetBindings` et des selectors pour cibler les clusters appropriés.

## Monitoring et conformité

Les violations sont reportées dans :
- L'interface RHACM (Governance → Policies)
- Les logs de Gatekeeper sur les managed clusters
- Les événements Kubernetes sur les ressources concernées

## Maintenance

### Mise à jour d'une politique

1. Modifier le template ou la constraint dans le répertoire `gatekeeper/`
2. Mettre à jour la politique ACM dans `policies/templates/`
3. Regénérer les politiques si nécessaire
4. Commit et push vers le dépôt Git
5. ArgoCD ou GitOps sync appliquera les changements

### Ajout d'une nouvelle politique

1. Créer un nouveau répertoire avec la structure standard
2. Créer le ConstraintTemplate et la Constraint dans `gatekeeper/`
3. Créer la politique ACM dans `policies/`
4. Ajouter des exemples dans `samples/`
5. Mettre à jour ce README

## Ressources

- [Gatekeeper Documentation](https://open-policy-agent.github.io/gatekeeper/)
- [RHACM Policy Documentation](https://access.redhat.com/documentation/en-us/red_hat_advanced_cluster_management_for_kubernetes/)
- [OPA Rego Language](https://www.openpolicyagent.org/docs/latest/policy-language/)

## Support

Pour toute question ou problème concernant ces politiques, veuillez contacter l'équipe plateforme.
