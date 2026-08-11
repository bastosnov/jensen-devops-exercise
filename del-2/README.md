# Del 2 — Kubernetes: Försök få ner JensenStore

**Beräknad tid:** cirka 2,5 timmar.

## Syfte

Del 2 är fristående. Ni behöver inte ha genomfört del 1 och använder inte imagen som publicerades där. Börja från den färdiga applikationen och Kubernetes-filerna i katalogen `del-2`.

Ni ska inte lära er hela Kubernetes i den här övningen.

## Lärandemål

Efter övningen ska ni kunna förklara och demonstrera:

- Pods
- Deployments
- repliker
- desired state
- self-healing
- high availability
- Services
- rolling updates
- rollback

Det viktigaste är att ni **ser** vad Kubernetes gör när ni försöker slå ut systemet.

---

## Tidsplan

| Tid | Moment |
| --- | --- |
| 0–15 min | Kontrollera klustret och bygg version 1 |
| 15–35 min | Deploya och undersök Pods och Service |
| 35–65 min | Radera Pods och observera desired state |
| 65–90 min | Skala och jämför self-healing med high availability |
| 90–115 min | Bygg version 2 och genomför rolling update |
| 115–135 min | Gör rollback och försök få ner tjänsten |
| 135–150 min | Undersök events och sammanfatta |

## Förberedelser

Ni behöver Docker, `kubectl` och ett lokalt Kubernetes-kluster, exempelvis Docker Desktop Kubernetes eller Minikube.

Alla kommandon ska köras från katalogen `del-2`, om inget annat anges. Kontrollera aktuell katalog och verktygen med:

```bash
pwd
docker version
kubectl version --client
kubectl cluster-info
```

**Kontrollpunkt:** Docker ska svara och `kubectl cluster-info` ska visa ett körande kluster innan ni fortsätter.

### Windows PowerShell

På Windows rekommenderas PowerShell tillsammans med Docker Desktop. Välj ett av följande Kubernetes-kluster:

1. Docker Desktop Kubernetes — enklast om det är tillgängligt i er Docker Desktop-installation.
2. Minikube med Docker-driver:

```powershell
minikube start --driver=docker
```

Kommandona `docker`, `kubectl` och `minikube` i resten av guiden kan köras oförändrade i PowerShell.

Bash-skripten i katalogen `scripts` är valfria. De kräver Git Bash eller WSL, men Windows-användare behöver inte köra dem: varje nödvändigt kommando står direkt i den här guiden.

Om ni testar endpoints från PowerShell använder ni `curl.exe` i stället för `curl`, exempelvis:

```powershell
curl.exe http://localhost:30080/health
```

---

## Scenario

JensenStore har vuxit.

API:et kör nu i tre repliker. En Kubernetes Service skickar trafik till de Pods som är redo.

Webbsidan visar vilken Pod som hanterade den senaste requesten.

Er uppgift är att:

1. köra systemet
2. se olika Pods svara
3. radera Pods
4. försöka få tjänsten att sluta svara
5. skala systemet
6. rulla ut en ny version
7. göra rollback

---

## 1. Kontrollera Kubernetes

Kör:

```bash
kubectl cluster-info
kubectl get nodes
```

### Titta efter

Noden ska vara:

```text
Ready
```

---

## 2. Bygg version 1

```bash
docker build -t jensenstore-api:v1 ./app
```

### Om ni använder Docker Desktop Kubernetes

Den lokala imagen brukar kunna användas direkt.

### Om ni använder Minikube

Ladda imagen:

```bash
minikube image load jensenstore-api:v1
```

---

## 3. Deploya JensenStore

```bash
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
```

Kontrollera:

```bash
kubectl get deployments
kubectl get pods
kubectl get services
```

### Frågor

- Hur många Pods finns?
- Hur många repliker är önskat?
- Varför har Pods olika namn?
- Vilken image kör de?

---

## 4. Öppna JensenStore i webbläsaren

### Docker Desktop Kubernetes

Öppna:

```text
http://localhost:30080
```

Testa även:

```text
http://localhost:30080/health
http://localhost:30080/products
```

### Minikube

Starta en tunnel till Servicen:

```bash
minikube service jensenstore-api --url
```

Kommandot skriver ut en lokal adress, exempelvis `http://127.0.0.1:51807`. Låt terminalen vara öppen och använd adressen som kommandot visar.

Testa även `/health` och `/products` genom att lägga sökvägen efter den visade adressen.

### Fallback om ni bara behöver nå applikationen

Om varken Docker Desktops NodePort eller Minikubes service-tunnel fungerar kan ni använda:

```bash
kubectl port-forward service/jensenstore-api 8080:80
```

och öppna:

```text
http://localhost:8080
```

`kubectl port-forward` ger åtkomst till applikationen, men samma session kan fortsätta skicka trafik till en enda Pod. Använd därför inte port-forward för momentet där ni ska observera lastbalansering.

### Titta på startsidan

Sidan visar:

- vilken Pod som svarade
- vilken version som körs
- requestnummer för just den Podden
- hur länge den Podden har varit igång

Sidan uppdateras automatiskt varje sekund.

### Viktigt

När en annan Pod svarar markeras det tydligt på sidan.

---

## 5. Se load balancing

Använd Docker Desktops NodePort eller adressen från `minikube service jensenstore-api --url`. Använd inte port-forward i detta moment.

Låt sidan vara öppen i 20–30 sekunder.

### Titta efter

Fältet:

```text
Request hanterades av Pod
```

kan växla mellan olika Pod-namn.

### Diskutera

- Varför får ni olika Pods?
- Behöver klienten känna till Pod-namnen?
- Vilken roll spelar Kubernetes Service?

---

## 6. Skjut ner en Pod

Öppna en terminal:

```bash
kubectl get pods -w
```

Öppna en annan:

```bash
kubectl get pods
```

Radera en Pod:

```bash
kubectl delete pod <pod-name>
```

### Titta samtidigt på webbsidan

Observera:

- den gamla Podden försvinner
- en ny Pod skapas
- sidan fortsätter svara
- Pod-namnet kan ändras

### Diskutera

Vem startade den nya Podden?

---

## 7. Desired State

Kör:

```bash
kubectl get deployment jensenstore-api
```

Ni har beskrivit:

```text
3 replicas
```

Kubernetes försöker därför hålla tre Pods igång.

Radera ytterligare en Pod.

### Fråga

Varför kommer den tillbaka?

Detta är kärnan i:

**desired state**

---

## 8. Försök slå ut flera Pods

Radera två Pods efter varandra.

```bash
kubectl delete pod <pod-1>
kubectl delete pod <pod-2>
```

Följ:

```bash
kubectl get pods -w
```

Ha webbsidan öppen samtidigt.

### Titta efter

- Hur snabbt ersätts Pods?
- Fortsätter sidan svara?
- Hur många `Ready` Pods finns under tiden?

---

## 9. Skala upp JensenStore

Skala till fem repliker:

```bash
kubectl scale deployment jensenstore-api --replicas=5
```

Kontrollera:

```bash
kubectl get pods
```

### Webbläsaren

Låt sidan fortsätta uppdatera.

Ni bör nu kunna se fler olika Pod-namn svara.

### Diskutera

När skulle JensenStore vilja gå från 3 till 5, 10 eller 50 repliker?

---

## 10. High Availability

Återställ till tre:

```bash
kubectl scale deployment jensenstore-api --replicas=3
```

Radera en Pod.

Webbsidan bör fortsätta fungera eftersom andra Pods fortfarande är `Ready`.

Skala sedan till en:

```bash
kubectl scale deployment jensenstore-api --replicas=1
```

Radera den enda Podden.

### Observera

Kubernetes skapar fortfarande en ny Pod.

Men under perioden innan den nya Podden är `Ready` kan tjänsten tillfälligt sakna en fungerande instans.

### Slutsats

**Self-healing är inte exakt samma sak som high availability.**

Flera repliker hjälper oss att fortsätta svara medan en trasig instans ersätts.

Återställ:

```bash
kubectl scale deployment jensenstore-api --replicas=3
```

---

## 11. Bygg version 2

```bash
docker build -t jensenstore-api:v2 ./app
```

Minikube:

```bash
minikube image load jensenstore-api:v2
```

Version 2 använder samma kod men visar:

```text
version: v2
```

via miljövariabeln i Kubernetes-manifestet.

---

## 12. Rolling Update

Applicera:

```bash
kubectl apply -f k8s/deployment-v2.yaml
```

Följ:

```bash
kubectl rollout status deployment/jensenstore-api
```

Ha webbsidan öppen.

### Titta efter

Versionen förändras till:

```text
v2
```

### Diskutera

- Försvann alla gamla Pods samtidigt?
- Kunde sidan fortsätta svara under uppdateringen?
- Varför är detta bättre än att stoppa allt och starta om?

---

## 13. Rollback

Visa historik:

```bash
kubectl rollout history deployment/jensenstore-api
```

Rulla tillbaka:

```bash
kubectl rollout undo deployment/jensenstore-api
```

Följ:

```bash
kubectl rollout status deployment/jensenstore-api
```

Titta på versionen i webbläsaren.

### Diskutera

Varför är rollback viktigt om en ny release innehåller ett kritiskt fel?

---

## 14. Försök få ner JensenStore

Ni får fem minuter.

### Regler

Ni får:

```bash
kubectl delete pod
```

Ni får inte:

- ta bort Deployment
- skala till 0
- stänga Kubernetes-klustret
- ta bort Servicen

### Målet

Försök få webbsidan att sluta fungera.

### Efteråt

Diskutera:

- Varför var det svårt?
- Vad höll systemet vid liv?
- Vad hade hänt med en ensam container startad med `docker run`?

---

## 15. Undersök vad Kubernetes gjorde

Testa:

```bash
kubectl describe deployment jensenstore-api
```

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```

```bash
kubectl logs <pod-name>
```

Ni behöver inte förstå allt.

Försök hitta:

- image
- replica count
- Pod status
- events
- container status

---

## Avslutande reflektion

Diskutera:

1. Vad är en Pod?
2. Vad är ett Deployment?
3. Vad är en Service?
4. Vad betyder desired state?
5. Varför kommer Pods tillbaka?
6. Vad betyder self-healing?
7. Varför hjälper flera repliker med high availability?
8. Vad händer under en rolling update?
9. Varför är rollback användbart?
10. När hade Kubernetes varit overkill?

---

## Städa efter övningen

```bash
kubectl delete -f k8s/service.yaml
kubectl delete deployment jensenstore-api
```
