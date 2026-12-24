## 1.1

C:\Users\Arthur\Documents\cda\déploiement\eval> git clone https://github.com/arthurb1348/pretmatos           
Cloning into 'pretmatos'...
remote: Enumerating objects: 27, done.
remote: Counting objects: 100% (27/27), done.
remote: Compressing objects: 100% (25/25), done.
remote: Total 27 (delta 0), reused 26 (delta 0), pack-reused 0 (from 0)
Receiving objects: 100% (27/27), 37.45 KiB | 4.16 MiB/s, done.

PS C:\Users\Arthur\Documents\cda\déploiement\eval> cd pretmatos 

C:\Users\Arthur\Documents\cda\déploiement\eval\pretmatos> docker compose up -d --build
[+] Building 674.0s (11/11) FINISHED                                                 
 => [internal] load local bake definitions                                      0.0s
 => => reading from stdin 583B                                                  0.0s
 => [internal] load build definition from Dockerfile                            0.0s
 => => transferring dockerfile: 169B                                            0.0s
 => [internal] load metadata for docker.io/library/node:latest                  2.6s
 => [internal] load .dockerignore                                               0.0s
 => => transferring context: 2B                                                 0.0s
 => [1/4] FROM docker.io/library/node:latest@sha256:92161bd46fb90ae229ff170d  608.6s
 => => resolve docker.io/library/node:latest@sha256:92161bd46fb90ae229ff170d73  0.0s
 => => sha256:0b21ba6908b3783cf6e8237c577abda94e42d93618ad3ec1f231 446B / 446B  0.2s
 => => sha256:c1b594005d380adc01343c23724a580983b82c8664bb 66.15MB / 66.15MB  363.4s
 => => sha256:d740291f4dc181bd513e99dd8bdbf3946472d91e2b68d8a6 3.33kB / 3.33kB  0.9s
 => => sha256:dd02494ead16a1ff24a4c73be11e5c9019b55a7e0ebf 68.01MB / 68.01MB  356.0s
 => => sha256:b1f6b78086fc3a0080de98def43aec85e44468b257 237.55MB / 237.55MB  600.7s
 => => sha256:698d49b613c78a19f8c2d838a0048c4fc6942f43eb91 25.62MB / 25.62MB  159.0s
 => => sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a804 49.50MB / 49.50MB  228.8s
 => => extracting sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1  1.5s
 => => extracting sha256:698d49b613c78a19f8c2d838a0048c4fc6942f43eb91b6a85d83e  0.6s
 => => extracting sha256:dd02494ead16a1ff24a4c73be11e5c9019b55a7e0ebf1eba25a4a  2.1s
 => => extracting sha256:b1f6b78086fc3a0080de98def43aec85e44468b25730b2fd33949  5.3s
 => => extracting sha256:d740291f4dc181bd513e99dd8bdbf3946472d91e2b68d8a619d13  0.0s
 => => extracting sha256:c1b594005d380adc01343c23724a580983b82c8664bbab9cffaa3  2.2s
 => => extracting sha256:0b21ba6908b3783cf6e8237c577abda94e42d93618ad3ec1f2314  0.0s
 => [internal] load build context                                               0.1s
 => => transferring context: 138.72kB                                           0.1s
 => [2/4] WORKDIR /app                                                          0.6s
 => [3/4] COPY . .                                                              0.1s
 => [4/4] RUN npm install                                                      55.3s
 => exporting to image                                                          6.2s
 => => exporting layers                                                         4.3s
 => => exporting manifest sha256:39d87cb4fb4bb529a70d4de144447a5b60a96ffa38d06  0.0s
 => => exporting config sha256:6d9c0aced914bcf2e6ac4cf38d49d87f69a0624f8937990  0.0s
 => => exporting attestation manifest sha256:c2f679973b1db89fb5861bc7aa0956069  0.0s
 => => exporting manifest list sha256:6e831a116225e1d02344f1699e14472df403d9b2  0.0s
 => => naming to docker.io/library/pretmatos-api:latest                         0.0s
 => => unpacking to docker.io/library/pretmatos-api:latest                      1.8s
 => resolving provenance for metadata file                                      0.0s
[+] up 5/5
 ✔ Image pretmatos-api             Built                                       674.2s
 ✔ Volume pretmatos_pretmatos-data Created                                       0.0s
 ✔ Network pretmatos_default       Created                                       0.0s
 ✔ Container pretmatos-db-1        Healthy                                      11.3s
 ✔ Container pretmatos-api-1       Started                                      11.2s

PS C:\Users\Arthur\Documents\cda\déploiement\eval\pretmatos> docker compose exec db mysql -upretmatos -p pretmatos -e "SELECT id, nom FROM materiels;"
Enter password: 
+----+-------------------------------+
| id | nom                           |
+----+-------------------------------+
|  1 | Portable Dell Latitude n°1   |
|  2 | Portable Dell Latitude n°2   |
|  3 | Portable Lenovo ThinkPad n°1 |
|  4 | Câble HDMI 2 m               |
|  5 | Adaptateur USB-C vers HDMI    |
|  6 | Casque audio Jabra            |
+----+-------------------------------+

C:\Users\Arthur\Documents\cda\déploiement\eval\pretmatos> cd api      
PS C:\Users\Arthur\Documents\cda\déploiement\eval\pretmatos\api> npm ci      

added 218 packages, and audited 219 packages in 26s

68 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities
npm notice
npm notice New patch version of npm available! 12.2.1 -> 12.2.3
npm notice Changelog: https://github.com/npm/cli/releases/tag/v12.2.3
npm notice To update run: npm install -g npm@12.2.3
npm notice

PS C:\Users\Arthur\Documents\cda\déploiement\eval\pretmatos\api> npm run lint
npm notice run pretmatos-api@1.0.0 lint
npm notice run eslint .

PS C:\Users\Arthur\Documents\cda\déploiement\eval\pretmatos\api>  npm run test:unit
npm notice run pretmatos-api@1.0.0 test:unit
npm notice run vitest run tests/unit

 RUN  v5.1.2 C:/Users/Arthur/Documents/cda/déploiement/eval/pretmatos/api

 ✓ tests/unit/app.test.js (8 tests) 89ms
 ✓ tests/unit/regles.test.js (9 tests) 5ms

 Test Files  2 passed (2)
      Tests  17 passed (17)
   Start at  09:43:41
   Duration  696ms (import 58%, tests 25%, transform 13%, worker 3%)

C:\Users\Arthur\Documents\cda\déploiement\eval\pretmatos\api> $env:DB_PORT="****"; $env:DB_USER="****"; $env:DB_PASSWORD="****"; $env:DB_NAME="****"

PS C:\Users\Arthur\Documents\cda\déploiement\eval\pretmatos\api> npm run test:integration
npm notice run pretmatos-api@1.0.0 test:integration
npm notice run vitest run tests/integration

 RUN  v5.1.2 C:/Users/Arthur/Documents/cda/déploiement/eval/pretmatos/api

 ✓ tests/integration/prets.test.js (4 tests) 128ms
   ✓ Le matériel, avec MySQL (1)
     ✓ liste le matériel du jeu de données, tout disponible 51ms
   ✓ Les prêts, avec MySQL (3)
     ✓ enregistre un prêt et rend le matériel indisponible 21ms
     ✓ refuse de prêter un matériel déjà prêté (409) 20ms
     ✓ enregistre le retour : le matériel redevient disponible 31ms

 Test Files  1 passed (1)
      Tests  4 passed (4)
   Start at  09:47:54
   Duration  652ms (import 62%, tests 26%, transform 11%, worker 1%)

C:\Users\Arthur\Documents\cda\déploiement\eval\pretmatos\api> docker compose up -d db                                                                  
[+] up 1/1
 ✔ Container pretmatos-db-1 Running                                              0.0s

PS C:\Users\Arthur\Documents\cda\déploiement\eval\pretmatos\api> npm ci              

added 218 packages, and audited 219 packages in 4s

68 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities


## 1.2 

PS C:\Users\Arthur\Documents\cda\déploiement\eval\pretmatos\api> npm run test:unit
npm notice run pretmatos-api@1.0.0 test:unit
npm notice run vitest run tests/unit

 RUN  v5.1.2 C:/Users/Arthur/Documents/cda/déploiement/eval/pretmatos/api

 ✓ tests/unit/app.test.js (8 tests) 76ms
 ✓ tests/unit/regles.test.js (10 tests) 6ms

 Test Files  2 passed (2)
      Tests  18 passed (18)
   Start at  11:10:29
   Duration  666ms (import 61%, tests 23%, transform 13%, worker 4%)

PS C:\Users\Arthur\Documents\cda\déploiement\eval\pretmatos\api> npm run test:integration
npm notice run pretmatos-api@1.0.0 test:integration
npm notice run vitest run tests/integration

 RUN  v5.1.2 C:/Users/Arthur/Documents/cda/déploiement/eval/pretmatos/api

 ✓ tests/integration/prets.test.js (5 tests) 191ms
   ✓ Le matériel, avec MySQL (1)
     ✓ liste le matériel du jeu de données, tout disponible 76ms
   ✓ Les prêts, avec MySQL (4)
     ✓ enregistre un prêt et rend le matériel indisponible 22ms
     ✓ refuse de prêter un matériel déjà prêté (409) 24ms
     ✓ enregistre le retour : le matériel redevient disponible 32ms
     ✓ refuse de rendre un prêt déjà rendu (409) 30ms

 Test Files  1 passed (1)
      Tests  5 passed (5)
   Start at  11:10:59
   Duration  715ms (import 55%, tests 34%, transform 10%, worker 1%)

## 3.1 

| Défaut | Famille | Correction |
|---|---|---|
| Mot de passe écrit en clair dans le Dockerfile | Sécurité | Suppression de DB_PASSWORD et injection de la variable au démarrage du conteneur |
| Application exécutée en root | Sécurité | Utilisation de USER node |
| Absence de .dockerignore et copie de fichiers potentiellement sensibles | Sécurité | Création du .dockerignore et copie ciblée |
| Utilisation de node:latest | Reproductibilité | Utilisation d'une version précise |
| Utilisation de npm install | Reproductibilité | Utilisation de npm ci |
| Copie de tout le projet avant l'installation des dépendances | Performance | Copie des fichiers package.json et package-lock.json en premier pour exploiter le cache Docker |
| Image trop lourde et installation des dépendances de dev | Performance | Utilisation d'une image slim et de npm ci --omit=dev |
| Démarrage avec CMD npm start | Exploitation | Utilisation de CMD ["node", "src/server.js"] |

## 3.2 

La suppression du fichier .env du suivi Git ne supprime pas son contenu de l'historique des commits.  
Les anciens mots de passe restent accessibles dans les anciennes versions du dépôt.

## 4.2

arthur@vm-arthur:~/pretmatos-test$ ls -R
.:
db  docker-compose.deploy.yml

./db:
schema.sql
arthur@vm-arthur:~/pretmatos-test$ export REPO=arthurb1348/pretmatos
arthur@vm-arthur:~/pretmatos-test$ export IMAGE_TAG=1.0.0
arthur@vm-arthur:~/pretmatos-test$ export HOST_PORT=8099
arthur@vm-arthur:~/pretmatos-test$ export DB_PASSWORD=essai
arthur@vm-arthur:~/pretmatos-test$ docker compose -p pretmatos-test -f docker-compose.deploy.yml config --quiet

arthur@vm-arthur:~/pretmatos-test$ docker compose -p pretmatos-test -f docker-compose.deploy.yml config --images
ghcr.io/arthurb1348/pretmatos-api:1.0.0
mysql:8.4

arthur@vm-arthur:~/pretmatos-test$ docker compose -p pretmatos-test -f docker-compose.deploy.yml up -d --wait
[+] up 5/5
 ✔ Image ghcr.io/arthurb1348/pretmatos-api:1.0.0 Pulled                                                                                                                                                     54.0s
 ✔ Network pretmatos-test_default                Created                                                                                                                                                     0.1s
 ✔ Volume pretmatos-test_pretmatos-data          Created                                                                                                                                                     0.0s
 ✔ Container pretmatos-test-db-1                 Healthy                                                                                                                                                    39.9s
 ✔ Container pretmatos-test-api-1                Healthy                                                                                                                                                    39.5s
arthur@vm-arthur:~/pretmatos-test$ docker compose -p pretmatos-test -f docker-compose.deploy.yml ps
NAME                   IMAGE                                     COMMAND                  SERVICE   CREATED              STATUS                        PORTS
pretmatos-test-api-1   ghcr.io/arthurb1348/pretmatos-api:1.0.0   "node src/server.js"     api       About a minute ago   Up 23 seconds                 0.0.0.0:8099->3000/tcp, [::]:8099->3000/tcp
pretmatos-test-db-1    mysql:8.4                                 "docker-entrypoint.s…"   db        About a minute ago   Up About a minute (healthy)   3306/tcp, 33060/tcp

arthur@vm-arthur:~/pretmatos-test$ curl http://localhost:8099/api/health
{"status":"ok","version":"1.0.0"}[16:29:35] arthur@vm-arthur:~/pretmatos-test$ curl http://localhost:8099/api/materiels
[{"id":1,"nom":"Portable Dell Latitude nÂ°1","categorie":"ordinateur","disponible":true},{"id":2,"nom":"Portable Dell Latitude nÂ°2","categorie":"ordinateur","disponible":true},{"id":3,"nom":"Portable Lenovo ThinkPad nÂ°1","categorie":"ordinateur","disponible":true},{"id":4,"nom":"CÃ¢ble HDMI 2 m","categorie":"cÃ¢ble","disponible":true},{"id":5,"nom":"Adaptateur USB-C vers HDMI","categorie":"cÃ¢ble","disponible":true},{"id":6,"nom":"Casque audio Jabra","categorie":"audio","disponible":true}][16:29:43] arthur@vm-arthur:~/pretmatos-test$

arthur@vm-arthur:~/pretmatos-test$ docker compose -p pretmatos-test -f docker-compose.deploy.yml down -v
[+] down 4/4
 ✔ Container pretmatos-test-api-1       Removed                                                                                                                                                             10.7s
 ✔ Container pretmatos-test-db-1        Removed                                                                                                                                                              1.6s
 ✔ Volume pretmatos-test_pretmatos-data Removed                                                                                                                                                              0.0s
 ✔ Network pretmatos-test_default       Removed                                                                                                                                                              0.2s
arthur@vm-arthur:~/pretmatos-test$ docker volume ls | grep pretmatos-test