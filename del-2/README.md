# Del 2 — Kubernetes: Försök få ner JensenStore

**Beräknad tid:** cirka 2,5 timmar.

## Syfte

Del 2 är fristående. Ni behöver inte ha genomfört del 1 och använder inte imagen som publicerades där. Börja från den färdiga applikationen och Kubernetes-filerna i katalogen `del-2`.

Ni ska inte lära er hela Kubernetes i den här övningen.

## Lärandemål

Efter övningen ska ni kunna förklara och demonstrera:

- Pod
- Deployment
- replika
- desired state
- self-healing
- high availability
- Service
- rolling update
- rollback

Det viktigaste är att ni **ser** vad Kubernetes gör när ni försöker slå ut systemet.

---

## Tidsplan

| Tid | Moment |
| --- | --- |
| 0–15 min | Starta och kontrollera Minikube-klustret samt bygg version 1 |
| 15–35 min | Skapa och undersök Pods och Service |
| 35–65 min | Radera Pods och observera desired state |
| 65–90 min | Skala och jämför self-healing med high availability |
| 90–115 min | Bygg version 2 och genomför rolling update |
| 115–135 min | Gör rollback och försök få ner tjänsten |
| 135–150 min | Undersök events och sammanfatta |

## Förutsättningar

Innan ni börjar måste följande vara installerat:

- Docker Desktop
- Minikube
- `kubectl`

Docker Desktop ska vara startat. I den här övningen används Docker som containerverktyg och Minikube som Kubernetes-kluster. Aktivera inte Kubernetes i Docker Desktop.

> **Miljö som stöds:** Övningen är utvecklad och testad för Minikube. Andra Kubernetes-miljöer, exempelvis Docker Desktop Kubernetes, Kind och k3d, stöds inte inom ramen för övningen. Instruktionerna nedan förutsätter därför att ni använder Minikube.

Alla kommandon ska köras från katalogen `del-2`, om inget annat anges. Öppna en terminal i katalogen och kontrollera verktygen:

```bash
pwd
docker version
minikube version
kubectl version --client
```

**Kontrollpunkt:** `pwd` ska visa katalogen `del-2`. De övriga kommandona ska fungera och visa versionsinformation innan ni fortsätter.

### macOS och Linux

Kör kommandona som de visas i guiden. De kräver inga Bash-specifika variabler eller hjälpskript.

### Windows PowerShell

På Windows rekommenderas PowerShell tillsammans med Docker Desktop och Minikube.

Kommandona `docker`, `kubectl` och `minikube` i resten av guiden kan köras oförändrade i PowerShell.

Bash-skripten i katalogen `scripts` är valfria. De kräver Git Bash eller WSL, men Windows-användare behöver inte köra dem: varje nödvändigt kommando står direkt i den här guiden.

Om ni testar API-endpoints från PowerShell använder ni `curl.exe` i stället för `curl`. Ersätt `URL-FRÅN-MINIKUBE` med hela adressen som Minikube visar i avsnittet **Öppna JensenStore i webbläsaren**.

```powershell
curl.exe URL-FRÅN-MINIKUBE/health
```

---

## Scenario

JensenStore har vuxit.

API:et kör nu med tre repliker, där varje replika är en Pod. En Service skickar trafik till de Pods som är redo.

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

## 1. Starta och kontrollera Kubernetes

Kontrollera först att Docker Desktop är startat. Starta sedan Kubernetes-klustret:

```bash
minikube start
```

Kommandot skapar klustret första gången. Om klustret redan finns startas det igen. Vänta tills Minikube meddelar att `kubectl` är konfigurerat för klustret.

Kontrollera klustret:

```bash
minikube status
kubectl cluster-info
kubectl get nodes
```

### Titta efter

I resultatet från `kubectl get nodes` ska nodens status vara:

```text
Ready
```

---

## 2. Bygg version 1

```bash
docker build -t jensenstore-api:v1 ./app
```

Docker-imagen finns först lokalt på datorn. Ladda därför in den i Minikube-klustret:

```bash
minikube image load jensenstore-api:v1
```

---

## 3. Skapa Kubernetes-resurserna

```bash
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
```

Vänta tills Deploymenten är klar:

```bash
kubectl rollout status deployment/jensenstore-api
```

Kontrollera sedan resurserna:

```bash
kubectl get deployments
kubectl get pods
kubectl get services
```

### Frågor

- Hur många Pods finns?
- Hur många repliker ska Deploymenten hålla igång?
- Varför har Pods olika namn?
- Vilken image kör de?

---

## 4. Öppna JensenStore i webbläsaren

### Åtkomst till API:t

Applikationen exponeras av en Service av typen `NodePort`. Låt Minikube öppna tjänsten:

```bash
minikube service jensenstore-api
```

Om webbläsaren inte öppnas automatiskt, kör i stället:

```bash
minikube service jensenstore-api --url
```

Kommandot returnerar adressen till API:t. Använd hela adressen som visas; porten väljs av Minikube och kan skilja sig mellan körningar.

**Låt terminalfönstret där `minikube service` körs vara öppet medan ni använder tjänsten.** Beroende på vilken driver Minikube använder kan kommandot skapa en tillfällig tunnel som stängs när kommandot avslutas.

Kommandot fortsätter att köras i terminalen medan tjänsten är öppen. Det är förväntat. Använd ett annat terminalfönster för resten av övningen.

Öppna startsidan och testa sedan `/health` och `/products` genom att lägga sökvägen efter adressen. Om Minikube exempelvis visar `http://127.0.0.1:PORT` använder ni `http://127.0.0.1:PORT/health` och `http://127.0.0.1:PORT/products`.

### Alternativ om `minikube service` inte fungerar

Använd endast följande alternativ om `minikube service jensenstore-api` och `minikube service jensenstore-api --url` inte fungerar:

```bash
kubectl port-forward service/jensenstore-api 8080:80
```

Låt även detta terminalfönster vara öppet och öppna:

```text
http://localhost:8080
```

`kubectl port-forward` ger åtkomst till applikationen, men anslutningen kan fortsätta skicka trafik till en enda Pod. **Använd därför inte `kubectl port-forward` i momentet där ni ska observera lastbalansering.**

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

## 5. Observera lastbalansering

Använd webbläsaren som öppnades av `minikube service jensenstore-api`. Om ni använde alternativet `--url`, använd den returnerade adressen. Använd inte `kubectl port-forward` i detta moment.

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

## 6. Radera en Pod och observera self-healing

Öppna en terminal och följ förändringarna i realtid:

```bash
kubectl get pods -w
```

Öppna en andra terminal och lista aktuella Pods:

```bash
kubectl get pods
```

Välj ett namn från listan och ersätt `POD-NAMN` i kommandot nedan. Skriv inte ordet `POD-NAMN` bokstavligt.

```bash
kubectl delete pod POD-NAMN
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

## 7. Desired state

Kör:

```bash
kubectl get deployment jensenstore-api
```

Deploymenten anger:

```text
3 repliker
```

Kubernetes försöker därför hålla tre Pods igång.

Lista aktuella Pods, välj en av dem och radera den på samma sätt som i föregående moment.

### Fråga

Varför kommer den tillbaka?

Detta är kärnan i:

**desired state**

---

## 8. Försök slå ut flera Pods

Lista aktuella Pods och välj två olika Pod-namn. Ersätt `POD-NAMN-1` och `POD-NAMN-2` innan ni kör kommandona:

```bash
kubectl get pods
kubectl delete pod POD-NAMN-1
kubectl delete pod POD-NAMN-2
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

## 10. High availability

Återställ till tre:

```bash
kubectl scale deployment jensenstore-api --replicas=3
```

Lista aktuella Pods och radera en av dem som i tidigare moment.

Webbsidan bör fortsätta fungera eftersom andra Pods fortfarande är `Ready`.

Skala sedan till en:

```bash
kubectl scale deployment jensenstore-api --replicas=1
```

Lista aktuella Pods igen och radera den enda Podden.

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

Ladda imagen i Minikube-klustret:

```bash
minikube image load jensenstore-api:v2
```

Version 2 använder samma kod men visar:

```text
version: v2
```

via miljövariabeln i Kubernetes-manifestet.

---

## 12. Rolling update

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
kubectl delete pod POD-NAMN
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

Undersök först Deploymenten och klustrets events:

```bash
kubectl describe deployment jensenstore-api
```

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```

Lista därefter aktuella Pods med `kubectl get pods`. Välj ett Pod-namn och ersätt `POD-NAMN` innan ni hämtar loggen:

```bash
kubectl logs POD-NAMN
```

Ni behöver inte förstå allt.

Försök hitta information om:

- image
- antal repliker
- Pod-status
- events
- containerstatus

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

Ta bort den Service och Deployment som skapades i övningen:

```bash
kubectl delete -f k8s/service.yaml
kubectl delete deployment jensenstore-api
```

## Stoppa Minikube

När städningen är klar kan ni stoppa Minikube-klustret:

```bash
minikube stop
```

Kommandot stoppar klustret men behåller det, så att det kan startas igen med `minikube start`.
