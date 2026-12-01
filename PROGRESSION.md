# Parcours Kubernetes : CKA → CKAD → CKS

Source principale : [School of DevOps, Kubernetes Tutorial](https://kubernetes-tutorial.schoolofdevops.com/)
Référence : [programmes officiels CNCF v1.37](https://github.com/cncf/curriculum) (vérifiés le 2026-12-01)
Environnement : macOS arm64, Docker (6 CPU / 8 Go), kubectl v1.36, cluster local KIND

**Légende**

- `K1xx`, `K2xx`… : lab du tutoriel School of DevOps
- ➕ : concept absent ou périmé dans le tutoriel, ajouté pour coller au programme actuel (source : doc officielle)
- ⚠️ : lab du tutoriel à ne pas suivre tel quel

Règle : ne passer à la phase suivante que lorsque tu sais refaire les commandes clés **sans regarder**.

---

# 🎯 CKA : Certified Kubernetes Administrator

Pondération de l'examen : Troubleshooting 30 %, Architecture 25 %, Réseau 20 %, Workloads 15 %, Storage 10 %.

## Phase 0 : Bases Docker (à survoler si tu connais déjà)

- [ ] D101 Operating Containers
- [ ] D102 Building and Publishing Images
- [ ] D103 Docker Networking
- [ ] D104 Docker Volumes

## Phase 1 : Fondamentaux

- [ ] K101 Installer Kubernetes avec KIND
- [ ] K102 Quickdive
- [ ] K103 Pods
- [ ] K104 Namespaces et ReplicaSets
- [ ] K105 Service Networking (ClusterIP, NodePort, LoadBalancer, Endpoints)
- [ ] K107 Deployments (rolling update, `kubectl rollout undo`)
- [ ] K110 ConfigMaps & Secrets
- [ ] K109 Mini projet
- [ ] Exercices XER001 (Pods), XER002 (ReplicaSets)
- [ ] ➕ Productivité kubectl dès le début : alias `k`, autocomplétion, `kubectl explain <ressource> --recursive`,
      `kubectl create ... --dry-run=client -o yaml > fichier.yaml`, `kubectl run`, `kubectl expose`

## Phase 2 : Storage (10 %)

- [ ] K108 Storage (PV, PVC, StorageClass)
- [ ] ➕ [Provisionnement dynamique](https://kubernetes.io/docs/concepts/storage/dynamic-provisioning/) : StorageClass par défaut, `volumeBindingMode: WaitForFirstConsumer`
- [ ] ➕ [Access modes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#access-modes) (RWO, ROX, RWX, **RWOP**) et
      [reclaim policies](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#reclaiming) (Retain, Delete), extension d'un PVC
- [ ] ➕ [Volumes éphémères](https://kubernetes.io/docs/concepts/storage/ephemeral-volumes/) : emptyDir, projected, volumes éphémères génériques

## Phase 3 : Workloads et scheduling (15 %)

- [ ] K205 DaemonSets & CronJobs
- [ ] K206 StatefulSets
- [ ] K303 Advanced Pod Scheduling (nodeSelector, affinité et anti-affinité, taints et tolerations)
- [ ] K301 Autoscaling avec HPA (nécessite metrics-server)
- [ ] K201 Advanced Pod Design
- [ ] ➕ [Requests et limits](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/), classes de QoS,
      [LimitRange](https://kubernetes.io/docs/concepts/policy/limit-range/), [ResourceQuota](https://kubernetes.io/docs/concepts/policy/resource-quotas/)
- [ ] ➕ [Topology spread constraints](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/)
- [ ] ➕ [PriorityClass et préemption](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/)
- [ ] ➕ [Static pods](https://kubernetes.io/docs/tasks/configure-pod-container/static-pod/) (`/etc/kubernetes/manifests`)
- [ ] ➕ [Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/job/) (completions, parallelism, backoffLimit)
- [ ] ➕ [PodDisruptionBudget](https://kubernetes.io/docs/tasks/run-application/configure-pdb/)

## Phase 4 : Services et réseau (20 %)

- [ ] K112 Ingress (contrôleur Ingress + ressources Ingress)
- [ ] K117 Gateway API (GatewayClass, Gateway, HTTPRoute)
- [ ] K113 Network Policies
- [ ] K803 Service Networking et kube-proxy
- [ ] K404 CNI
- [ ] ➕ [CoreDNS](https://kubernetes.io/docs/tasks/administer-cluster/coredns/) : noms DNS des Services et des Pods
      ([doc DNS](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)), ConfigMap `coredns`,
      [débogage DNS](https://kubernetes.io/docs/tasks/administer-cluster/dns-debugging-resolution/)
- [ ] ➕ NetworkPolicies avancées : default deny ingress/egress, autoriser le DNS en egress, `namespaceSelector` + `podSelector`
- [ ] ➕ Gateway API avancée : terminaison TLS, routage par en-tête, répartition du trafic par poids, migration Ingress → Gateway
- [ ] ➕ Services headless, ExternalName, [EndpointSlices](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/)

## Phase 5 : Architecture, installation et configuration (25 %)

- [ ] K802 Explorer le control plane
- [ ] K111 RBAC (Role, ClusterRole, RoleBinding, `kubectl auth can-i`)
- [ ] K401 Utilisateurs, groupes et autorisations
- [ ] ⚠️ K400 kubeadm : lab ancien (époque v1.8), à remplacer par les ➕ ci-dessous
- [ ] K304 Administration du cluster (ResourceQuota, cordon, drain)
- [ ] K115 Écrire des charts Helm
- [ ] K805 Controllers et CRDs
- [ ] K806 Operators
- [ ] ➕ Préparer l'infrastructure : 3 VMs Ubuntu avec [Multipass](https://canonical.com/multipass) ou [Lima](https://lima-vm.io/),
      modules noyau, sysctl, swap, [containerd](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)
- [ ] ➕ [Installer kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/) (dépôt `pkgs.k8s.io`)
      et [créer un cluster](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/)
      (`kubeadm init`, `kubeadm join`, `kubeadm token create --print-join-command`)
- [ ] ➕ [Mise à jour du cluster avec kubeadm](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/) :
      d'abord le control plane, puis chaque worker (drain → upgrade → uncordon)
- [ ] ➕ [Sauvegarde et restauration d'etcd](https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/#backing-up-an-etcd-cluster)
      (`etcdctl snapshot save` / `etcdutl snapshot restore`)
- [ ] ➕ [Certificats kubeadm](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-certs/) : `kubeadm certs check-expiration` / `renew`
- [ ] ➕ [Control plane en haute disponibilité](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/high-availability/)
      (etcd empilé ou externe, load balancer devant l'API)
- [ ] ➕ [Kustomize](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/kustomization/) : base et overlays, patches, `kubectl apply -k`
- [ ] ➕ Helm côté utilisateur : `helm repo add`, `install`, `upgrade`, `rollback`, `--set` / `-f values.yaml`, `helm template`
- [ ] ➕ Interfaces d'extension : savoir expliquer CRI (containerd, `crictl`), CNI (Calico, Cilium, Flannel), CSI
- [ ] ➕ Installer un operator via ses CRDs (par exemple cert-manager), lire une CRD avec `kubectl explain`
- [ ] ➕ ServiceAccounts et [tokens](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/)
      (`kubectl create token`), kubeconfig (contexts, `kubectl config use-context`)

## Phase 6 : Troubleshooting (30 %, le plus gros bloc)

- [ ] K305 Cluster Troubleshooting
- [ ] Troubleshooting Tips (`12_troubleshooting/`)
- [ ] Logging
- [ ] XER003 Déployer la stack Instavote (projet de synthèse)
- [ ] ➕ Nodes en panne : `systemctl status kubelet`, `journalctl -u kubelet`, config du kubelet (`/var/lib/kubelet/config.yaml`)
- [ ] ➕ Composants du control plane en panne : manifests cassés dans `/etc/kubernetes/manifests`, `crictl ps -a`, `crictl logs`
- [ ] ➕ [Surveillance des ressources](https://kubernetes.io/docs/tasks/debug/debug-cluster/resource-metrics-pipeline/) :
      metrics-server, `kubectl top nodes` / `kubectl top pods --sort-by`
- [ ] ➕ Sorties des conteneurs : `kubectl logs` (`-c`, `--previous`, `-f`, `--all-containers`), `kubectl events`
- [ ] ➕ [Débogage](https://kubernetes.io/docs/tasks/debug/) : `kubectl debug` (conteneurs éphémères, debug d'un node),
      Services sans endpoints, sélecteurs incorrects, NetworkPolicies bloquantes, DNS

## Phase 7 : Préparation à l'examen CKA

- [ ] Vitesse : chronométrer chaque tâche ; utiliser uniquement kubernetes.io/docs (seule doc autorisée)
- [ ] Scénarios gratuits sur [Killercoda](https://killercoda.com/) (CKA)
- [ ] Simulateur killer.sh (2 sessions incluses avec l'inscription)
- [ ] Vérifier la version de Kubernetes de l'examen sur la page officielle avant de réserver

---

# 🎯 CKAD : Certified Kubernetes Application Developer

Une bonne partie est déjà acquise avec la CKA. On ne travaille ici que ce qui manque ou ce qu'il faut approfondir.

## Application Design and Build (20 %)

- [ ] ➕ Construire et modifier des images : Dockerfile, builds multi-stage, `docker` / `podman build`, tag, push, `save`
- [ ] Choisir la bonne ressource de workload (Deployment, DaemonSet, StatefulSet, Job, CronJob) : révision des labs K205 et K206
- [ ] K201 Advanced Pod Design : patterns multi-conteneurs
- [ ] ➕ [Sidecars natifs](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/) (`initContainers` avec `restartPolicy: Always`),
      init containers, adapter, ambassador
- [ ] Volumes persistants et éphémères : révision de la phase 2 de la CKA

## Application Deployment (20 %)

- [ ] K403 Stratégies de déploiement (blue/green, canary avec les primitives natives)
- [ ] K107 Rolling updates (`maxSurge`, `maxUnavailable`, `kubectl rollout history/status/pause/resume`)
- [ ] Helm : K113 Prometheus et Grafana avec Helm, K116 Publier des charts
- [ ] ➕ Kustomize : révision de la phase 5 de la CKA

## Application Observability and Maintenance (15 %)

- [ ] K204 Health Checks : liveness, readiness, ➕ startup probes
- [ ] ➕ [API dépréciées](https://kubernetes.io/docs/reference/using-api/deprecation-guide/) : `kubectl api-resources`, `kubectl api-versions`,
      migrer un manifest vers la bonne `apiVersion`
- [ ] ➕ Outils CLI : `kubectl top`, `kubectl events`, `kubectl get -w`, `-o jsonpath` / `custom-columns`
- [ ] K114 Logs avec Loki (optionnel) ; `kubectl logs` : révision
- [ ] ➕ `kubectl debug`, `kubectl exec`, `kubectl port-forward`

## Application Environment, Configuration and Security (25 %)

- [ ] ➕ Utiliser des CRDs et des Operators en tant que développeur (créer des ressources personnalisées)
- [ ] ➕ [Authentification, autorisation et admission control](https://kubernetes.io/docs/reference/access-authn-authz/) : vue d'ensemble
- [ ] ➕ Requests, limits et quotas : révision de la phase 3 de la CKA
- [ ] K110 ConfigMaps et Secrets (env, envFrom, volumes, `immutable`)
- [ ] ➕ [ServiceAccounts](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/) : `automountServiceAccountToken`
- [ ] ➕ [SecurityContext](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/) : `runAsUser`, `runAsNonRoot`,
      `readOnlyRootFilesystem`, `allowPrivilegeEscalation`, capabilities (add/drop)

## Services and Networking (20 %)

- [ ] K113 Network Policies (bases)
- [ ] K105 Services : exposer une application et diagnostiquer un problème d'accès
- [ ] K112 Ingress

---

# 🎯 CKS : Certified Kubernetes Security Specialist

⚠️ Il faut une **CKA valide** pour passer la CKS. Le tutoriel couvre peu ce programme, l'essentiel vient de la doc officielle et de la documentation des outils.

## Cluster Setup (15 %)

- [ ] K113 Network Policies : restreindre l'accès au niveau du cluster (default deny, isolation des namespaces)
- [ ] ➕ [kube-bench](https://github.com/aquasecurity/kube-bench) : CIS Benchmark (etcd, kubelet, kube-apiserver), corriger les écarts signalés
- [ ] ➕ [Ingress avec TLS](https://kubernetes.io/docs/concepts/services-networking/ingress/#tls) (Secret de type `kubernetes.io/tls`)
- [ ] ➕ Protéger les métadonnées des nodes (endpoint cloud `169.254.169.254` bloqué par une NetworkPolicy en egress)
- [ ] ➕ Vérifier les binaires de la plateforme (`sha512sum` comparé aux sommes publiées)

## Cluster Hardening (15 %)

- [ ] K111 RBAC : moindre privilège
- [ ] ➕ ServiceAccounts : désactiver le montage automatique du token, ne pas utiliser le compte `default`
- [ ] ➕ Restreindre l'accès à l'API : désactiver l'accès anonyme, [modes d'autorisation](https://kubernetes.io/docs/reference/access-authn-authz/authorization/), NodeRestriction
- [ ] ➕ Mettre à jour Kubernetes pour corriger les vulnérabilités : révision du `kubeadm upgrade` de la CKA

## System Hardening (10 %)

- [ ] ➕ Réduire la surface d'attaque de l'OS hôte (services, paquets, ports ouverts)
- [ ] ➕ IAM au moindre privilège (utilisateurs Linux, accès SSH)
- [ ] ➕ Limiter l'accès réseau externe (pare-feu `ufw`)
- [ ] ➕ [AppArmor](https://kubernetes.io/docs/tutorials/security/apparmor/) : charger un profil, l'appliquer avec `securityContext.appArmorProfile`
- [ ] ➕ [seccomp](https://kubernetes.io/docs/tutorials/security/seccomp/) : `RuntimeDefault`, profils `Localhost`

## Minimize Microservice Vulnerabilities (20 %)

- [ ] K112 Pod Security Admission ([Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/) : privileged, baseline, restricted)
- [ ] ➕ [Chiffrer les Secrets dans etcd](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/) (`EncryptionConfiguration`)
- [ ] ➕ Isolation : multi-tenancy, [RuntimeClass](https://kubernetes.io/docs/concepts/containers/runtime-class/), conteneurs sandboxés (gVisor)
- [ ] ➕ Chiffrement Pod à Pod : K804 Cilium (WireGuard/IPsec) ou K810 Istio (mTLS)
- [ ] ➕ [Admission control](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/) :
      [ValidatingAdmissionPolicy](https://kubernetes.io/docs/reference/access-authn-authz/validating-admission-policy/), webhooks (OPA Gatekeeper / Kyverno)

## Supply Chain Security (20 %)

- [ ] ➕ Réduire la taille des images de base (distroless, alpine, multi-stage, utilisateur non root)
- [ ] ➕ Connaître sa supply chain : SBOM ([Syft](https://github.com/anchore/syft) ou `trivy sbom`), CI/CD, registres
- [ ] ➕ Sécuriser la supply chain : registres autorisés (admission policy), signature et vérification d'images ([cosign](https://docs.sigstore.dev/))
- [ ] ➕ Analyse statique : [Trivy](https://trivy.dev/) (images), [Kubesec](https://kubesec.io/), [KubeLinter](https://github.com/stackrox/kube-linter) (manifests)

## Monitoring, Logging and Runtime Security (20 %)

- [ ] ➕ [Falco](https://falco.org/docs/) : analyse comportementale, lire et modifier des règles, détecter un shell dans un conteneur
- [ ] ➕ Investiguer une attaque : retrouver le pod et le processus en cause à partir d'alertes et de logs
- [ ] ➕ Immutabilité des conteneurs : `readOnlyRootFilesystem`, pas de privilèges, pas de shell
- [ ] ➕ [Audit logs](https://kubernetes.io/docs/tasks/debug/debug-cluster/audit/) : écrire une audit policy, l'activer sur le kube-apiserver

---

## Notes de session
<!-- Ajoute ici ce que tu as appris, les commandes à retenir, les erreurs rencontrées -->
