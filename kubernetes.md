## ******PRESENTATION******

Kubernetes est un projet Open Source créé par Google en 2015. Il permet d’automatiser le déploiement et la gestion d’applications multi-container à l’échelle. Il s’agit d’un système permettant d’exécuter et de coordonner des applications containerisées sur un cluster de machines. C’est une plateforme conçue pour gérer entièrement le cycle de vie des applications et services containerisés en utilisant des méthodes de prédictibilité, de scalabilité et de haute disponibilité. Principalement compatible avec Docker, Kubernetes peut fonctionner avec n’importe quel système de container conforme au standard Open Container Initiative en termes de formats d’images et d’environnements d’exécution. De par son caractère open source, Kubernetes peut aussi être utilisé librement par n’importe qui, n’importe où.

**Architecture de Kubernetes**

L’architecture de Kubernetes est définie par deux types de noeuds :
* Un noeud maître (appelé « Master ») chargé d’orchestrer le cluster (il ne contient pas d’autre service que Kubernetes)
* Des noeuds esclaves (appelé « minions » ou « nodes »), correspondant à des hôtes Docker

**Fonctionnement**

Les architectures Kubernetes reposent sur plusieurs concepts et abstractions : certaines existaient déjà auparavant, d’autres lui sont spécifiques. La principale abstraction sur laquelle repose Kubernetes est le cluster, à savoir le groupe de machines exécutant Kubernetes et les containers qu’il gère.
Un cluster Kubernetes doit avoir un master : le système qui commande et contrôle toutes les autres machines du cluster. Un cluster Kubernetes hautement disponible réplique les fonctions du master sur les différentes machines, mais seul un master à la fois exécute le controller-manager et le scheduler.
Chaque cluster contient des noeuds Kubernetes. Il peut s’agir de machines physiques ou virtuelles. Les noeuds quant à eux exécutent des pods : les objets Kubernetes les plus basiques pouvant être créés ou gérés. Chaque pod représente une seule instance d’une application ou d’un processus en cours d’exécution sur Kubernetes, et se constitue d’un ou plusieurs containers. Tous les containers sont lancés et répliqués en groupe dans le pod. Ainsi, l’utilisateur peut se concentrer sur l’application plutôt que sur les containers.
Le controller est une autre abstraction permettant de gérer la façon dont les pods sont déployés, créés ou détruits. En fonction des différentes applications à gérer, il existe différents pods. Une autre abstraction est le service, qui permet d’assurer la persistance des applications même si les pods sont détruits. Le service décrit la façon dont un groupe de pods peut être accédé via le réseau.
On dénombre d’autres composants clés de Kubernetes. Le scheduler répartit les workloads entre les noeuds pour assurer l’équilibre entre les ressources, et garantir que les déploiements correspondent aux besoins des applications. Le controller manager quant à lui assure que l’état du système (applications, workloads…) correspond à l’état désiré défini dans les paramètres de configuration Etcd.

**Utilité de Kubernetes**

Le principal intérêt de Kubernetes est de permettre aux entreprises de se focaliser sur la façon dont ils veulent que les applications fonctionnent, plutôt que sur des détails spécifiques d’implémentation. Grâce aux abstractions permettant de gérer des groupes de containers, les comportements dont ils ont besoin sont dissociés des composants qui les fournissent.
Kubernetes permet ainsi d’automatiser et de simplifier plusieurs tâches. Tout d’abord, on peut citer le déploiement d’applications multi-container. De nombreuses applications résident dans plusieurs containers (base de données, front end web, serveur de cache…), et les microservices sont également développés sur ce modèle. Généralement, les différents services sont liés par API et des protocoles web.
Cette approche présente des avantages sur le long terme, mais demande beaucoup de travail sur le court terme. Kubernetes permet de réduire les efforts nécessaires. L’utilisateur indique à Kubernetes comment composer une application à partir d’un ensemble de containers, et la
plateforme prend en charge le déploiement et assure la synchronisation des composants entre eux.
Cet outil simplifie aussi le scaling d’applications containérisées. En effet, les applications ont besoin d’être mises à l’échelle pour suivre la demande et optimiser l’usage des ressources. Kubernetes permet d’automatiser cette mise à l’échelle. La plateforme permet aussi le déploiement continu de nouvelles versions d’applications, éliminant les temps de maintenance. Ses mécanismes permettent de mettre à jour les images de containers et même de revenir en arrière en cas de problème.

## ****AVANTAGES****

Le principal avantage de la technologie Kubernetes est qu'elle vous offre une plateforme dédiée à la planification et à l'exécution de conteneurs sur des clusters de machines physiques ou virtuelles. Autrement dit, elle vous aide à mettre en oeuvre et à utiliser une infrastructure de conteneurs dans vos environnements de production. Kubernetes vise avant tout l'automatisation des tâches opérationnelles, c'est pourquoi cette technologie vous permet d'effectuer un grand nombre des tâches que d'autres plateformes d'applications et systèmes de gestion vous permettent déjà de faire, mais pour vos conteneurs.
Avec Kubernetes, vous pouvez :
* orchestrer des conteneurs sur plusieurs hôtes ;

* optimiser l'utilisation de votre matériel afin de maximiser les ressources requises pour l'exécution de vos applications d'entreprise ;

* contrôler et automatiser les déploiements et mises à jour d'applications ;

* monter et ajouter des systèmes de stockage pour exécuter des applications avec état ;

* mettre à l'échelle des applications conteneurisées et leurs ressources à la volée ;

* gérer des services de façon déclarative et garantir ainsi que les applications déployées s'exécutent toujours de la manière dont vous les avez déployées ;

* vérifier l'intégrité de vos applications et les réparer automatiquement grâce au placement, au démarrage, à la réplication et à la mise à l'échelle automatique.


## ****INCONVÉNIENT****

Tout d’abord, Docker se révèle plus simple à utiliser que Kubernetes. L’un des défauts souvent reproché à Kubernetes est en effet sa complexité. Par exemple, Kubernetes est très long à installer et à configurer, et nécessite une certaine planification car les noeuds doivent être définis avant de débuter. La procédure diffère également pour chaque système d’exploitation.
De plus, concernant l’administration du réseau (notamment le SDN) Kubernetes impose 3 prérequis fondamentaux afin de fonctionner :
* Tous les conteneurs peuvent communiquer avec les autres conteneurs sans NAT
* Tous les nodes peuvent communiquer avec tous les conteneurs (vice versa) sans NAT
* L’IP visible d’un conteneur est la même aussi bien à l’intérieur de ce dernier que pour les autres conteneurs
Cela signifie qu’on ne peut pas simplement prendre deux machines exécutant Docker et s’attendre à ce que Kubernetes les gère. On doit s’assurer que les exigences soient respectées. Pour cela, on peut par exemple utiliser une surcouche réseau appelée Flannel (solution recommandée par Kubernetes).
Aussi, il n’existe pas vraiment de fonctionnalités liées à la sécurité dans le cluster. Pour permettre l’isolation d’application lors de leur exposition, il faut créer des règles d’acceptation de trafic appelées « Network policies ». Pour gérer les droits/accès des utilisateurs, il faut définir des « namespaces » et y assigner des utilisateurs manuellement.