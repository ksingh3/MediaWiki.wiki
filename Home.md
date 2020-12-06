Welcome to the MediaWiki wiki!

Login to docker hub
docker login

Build application image:
cd MediaWiki/Docker/Application
docker build -t ksingh3/mediawiki:deploy .

Build database image: 
cd /MediaWiki/Docker/Database
docker build -t ksingh3/mediawiki:db .

Tested with Helm v3.1.3

To setup helm use below link
https://github.com/helm/helm/releases 


Create a namespace 
kubectl create ns wm

Install Maridb chart
cd MediaWiki/Charts/mywiki-db
helm3 upgrade --install mywiki-db -f values.yaml . -n wm


Login to Database pod 
export POD_NAME=$(kubectl get pods --namespace wm -l "app.kubernetes.io/name=mywiki-db,app.kubernetes.io/instance=mywiki-db" -o jsonpath="{.items[0].metadata.name}")
kubectl exec -it $POD_NAME -n wm bash

Open mysql terminal
mysql

Run to give perms to root user
GRANT ALL PRIVILEGES ON *.* TO 'root'@'%'; FLUSH PRIVILEGES;

Exit

hostname for Mariadb will be 
mywiki-db.wm.svc.cluster.local



Install teh application
MediaWiki/Charts/mywiki
helm upgrade --install mywiki -f values.yaml . -n wm


port forward to acces from local
 export POD_NAME=$(kubectl get pods --namespace wm -l "app.kubernetes.io/name=mywiki,app.kubernetes.io/instance=mywiki" -o jsonpath="{.items[0].metadata.name}")
 kubectl --namespace wm port-forward $POD_NAME 8080:80
