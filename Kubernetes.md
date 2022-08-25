Un service web est exposée ici : http://137.184.130.162:30915

# Configuration

1. Kubernetes Deployment
```
# kubernetes.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: admin
spec:
  replicas: 2                   # Nombre d'instances souhaitées
  selector:
    matchLabels:
      app: admin
  template:
    metadata:
      labels:
        app: admin
    spec:
      containers:
      - image: nginx           # Nom de l'image sur laquelle chaque réplique est basée
        name: admin
        imagePullPolicy: Always
        resources:
          requests:
            memory: "32Mi"
            cpu: "0.2"
          limits:
            memory: "64Mi"
            cpu: "0.5"
        ports:
        - containerPort: 80
          protocol: TCP
---
...
```

Le déploiement Kubernetes permet de créer une ou plusieurs instances d'une même image Docker ajoutée en paramètres. 


2. Kubernetes Service
```
# kubernetes.yaml
...

apiVersion: v1
kind: Service
metadata:
  name: admin
  labels:
    run: admin
spec:
  ports:
  - port: 80
    protocol: TCP
    targetPort: 80
  selector:
    app: admin
  type: NodePort
```

Pour pouvoir accéder aux ressources déployées sur le serveur, il faut encore ajouter une ressource de type Service. Cette ressource permet de définir la méthode d'accès ainsi que le port sur lequel il devrait être accessible. Un service de type NodePort permet de déployer une application sur l'adresse ip de chaque nœud (machine physique) du Cluster K8s et sur un port disponible dans la plage d'adresses définie par défaut. 

Une fois créé, ces ressources doivent être déployées dans le Cluster Kubernetes : `kubectl apply -f kubernetes.yaml`. Plusieurs ressources peuvent être définies dans le même fichier