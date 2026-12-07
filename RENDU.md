# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom :** SAMAH Lounes
**Groupe :** RS1

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > 3 nœuds, tous `Ready` (k3s v1.35.5) :
   > - `k3d-lab-server-0` (172.18.0.2) : rôle `control-plane`. Il héberge l'API Server, le scheduler et le stockage de l'état du cluster.
   > - `k3d-lab-agent-0` (172.18.0.4) et `k3d-lab-agent-1` (172.18.0.3) : rôle `<none>`, ce sont les workers qui exécutent les pods.
   >
   > Avec k3s, le control-plane n'a pas de taint par défaut et peut aussi exécuter des pods (par exemple `metrics-server` et un `svclb-traefik` tournent sur `server-0`).
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   > `docker ps` montre 4 conteneurs :
   > - `k3d-lab-server-0`, `k3d-lab-agent-0`, `k3d-lab-agent-1` (image `rancher/k3s:v1.35.5-k3s1`) ;
   > - `k3d-lab-serverlb` (image `k3d-proxy`), le load balancer qui redirige le port 8081 du Codespace vers le port 80 du cluster. Ce n'est pas un nœud Kubernetes.
   >
   > Concrètement, dans k3d, un nœud est un conteneur Docker qui fait tourner k3s, avec son propre runtime containerd à l'intérieur. Ses IP en 172.18.0.x sont celles du réseau Docker `k3d-lab`. On simule donc plusieurs machines sur une seule VM. Les pods tournent à l'intérieur de ces conteneurs et ont des IP en 10.42.x.x.
   >
   > Sur le cluster « vide », 9 pods système tournent déjà dans le namespace `kube-system` : coredns, local-path-provisioner, metrics-server, traefik, 3 × svclb-traefik et 2 jobs `helm-install-*` en `Completed`.

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   > `kubectl create deployment web --image=nginx` a créé 3 objets en cascade :
   > - un **Deployment** `web`, qui décrit l'état désiré (image nginx, 1 réplica) ;
   > - un **ReplicaSet** `web-68d995574f`, créé par le Deployment, qui maintient le bon nombre de pods (le suffixe est un hash du template de pod) ;
   > - un **Pod** `web-68d995574f-xxxxx`, créé par le ReplicaSet, qui exécute le conteneur nginx.
   >
   > Le **Service** `web` (ClusterIP 10.43.46.52, port 80) n'est pas créé par `create deployment` mais par `kubectl expose`. Le Service `kubernetes` existait déjà : c'est l'accès interne à l'API Server.
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   > En observant avec `kubectl get pods -w`, le pod supprimé `web-68d995574f-lp9xd` est passé en `Terminating` puis `Completed`. Au même moment, un nouveau pod `web-68d995574f-qsrj6` a été créé et est passé de `Pending` à `ContainerCreating` puis `Running`, en environ 1 seconde. Le nom a changé : même préfixe (celui du ReplicaSet), autre suffixe.
   >
   > C'est le ReplicaSet qui l'a recréé. Il vérifie en permanence que le nombre de pods réels correspond au nombre désiré (1). Dès qu'il en manque un, il en crée un nouveau : c'est la **boucle de réconciliation** (état désiré contre état réel), qui assure l'auto-réparation. Le pod est remplacé, pas redémarré : c'est un objet neuf, avec un nouveau nom et une nouvelle IP.

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   > Non. Après la suppression du pod `web-68d995574f-qsrj6` et le relancement du tunnel, la page affiche de nouveau « Welcome to nginx! » au lieu de « Bienvenue sur mon site Web ».
   >
   > Le système de fichiers d'un conteneur est **éphémère**. La modification faite avec `kubectl exec` n'existait que dans la couche en écriture de ce conteneur précis. Le ReplicaSet a recréé un pod neuf à partir de l'image `nginx` d'origine, qui ne contient pas la modification. Toute modification manuelle dans un conteneur est donc perdue à son remplacement : il faut décrire le contenu en dehors du conteneur (image, ConfigMap, volume).
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   > Même lancé sur `svc/web`, un `kubectl port-forward` ne passe pas par le load balancing du Service. Au démarrage, il choisit **un seul pod** derrière le Service et ouvre un tunnel directement vers lui, via l'API Server et le kubelet du nœud. Quand ce pod est supprimé, le tunnel pointe vers un pod qui n'existe plus : les connexions échouent (l'erreur n'apparaît dans `/tmp/web.log` qu'au moment où une requête passe par le tunnel), et le tunnel ne bascule pas automatiquement vers le nouveau pod. Il faut le relancer pour qu'il s'attache au nouveau pod.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   >
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   >

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   ```
   NAME                   READY   STATUS    RESTARTS   AGE    IP          NODE               NOMINATED NODE   READINESS GATES
   site-75775484b-4qt4p   1/1     Running   0          7s     10.42.2.7   k3d-lab-server-0   <none>           <none>
   site-75775484b-csxns   1/1     Running   0          4m1s   10.42.0.9   k3d-lab-agent-0    <none>           <none>
   site-75775484b-tk2lj   1/1     Running   0          7s     10.42.1.6   k3d-lab-agent-1    <none>           <none>
   ```
   > Répartis sur : k3d-lab-agent-0, k3d-lab-agent-1, k3d-lab-server-0. C'est le scheduler qui choisit.
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    > Le nouveau pod était en `ImagePullBackOff` (ErrImagePull puis ImagePullBackOff). La cause se trouve dans les Events de `kubectl describe pod -l app=site` : l'image `nginx:9.99` n'existe pas, donc Kubernetes n'arrive pas à la télécharger.
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    > Oui. Avec le rolling update, Kubernetes ne supprime les anciens pods que quand les nouveaux sont prêts. Le nouveau pod n'a jamais démarré, donc les 3 pods en 1.28 ont continué à servir le site.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    > https://supreme-umbrella-5gqwxj75r7wxf779p-8585.app.github.dev/ https://supreme-umbrella-5gqwxj75r7wxf779p-8585.app.github.dev/
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    > Oui, `kubectl get deploy mario` le montre comme les autres. C'est un Deployment normal, avec juste quelques labels ou annotations ajoutés par Portainer. À l'inverse, Portainer marque `site` et `web` comme « External » parce qu'ils ont été créés avec kubectl. Les deux passent par le même composant, l'API Server : Portainer n'est qu'une interface graphique au-dessus. Oui, `kubectl get deploy mario` le montre comme les autres. C'est un Deployment normal, avec juste quelques labels ou annotations ajoutés par Portainer. À l'inverse, Portainer marque `site` et `web` comme « External » parce qu'ils ont été créés avec kubectl. Les deux passent par le même composant, l'API Server : Portainer n'est qu'une interface graphique au-dessus.

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    > **A** : Ingress `site` via Traefik sur le port 8081. Quand on supprime des pods, le site reste accessible : l'Ingress passe par le Service, qui envoie vers les pods prêts, contrairement au port-forward qui est attaché à un seul pod.
    > **B** : ajout d'une readinessProbe HTTP sur `/` et de requests/limits (50m/100m CPU, 32Mi/64Mi RAM). Si la probe pointe vers `/nope`, nginx répond 404, le pod reste `Running` mais en `0/1` (pas Ready), il ne reçoit pas de trafic et le rolling update reste bloqué.
    > **C** : avec `drain`, les pods de `agent-0` ont été évincés et recréés sur les autres nœuds (le nœud passe en SchedulingDisabled). Après `uncordon`, ils ne reviennent pas tout seuls : Kubernetes ne rééquilibre pas les pods qui tournent déjà, seuls les nouveaux pods pourront aller sur `agent-0`.
    > **D** : namespace `prod` créé avec une 2ᵉ copie du site. Dans Portainer, on voit deux `site` séparés par namespace : mêmes noms, mais des objets isolés.

---

**Score obtenu avec `./scripts/check.sh` :** 18 / 18
