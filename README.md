# DevOps Exercise — JensenStore

Två praktiska övningar om vägen från kod till en containeriserad applikation som körs i Kubernetes.

## Övningens delar

### Del 1 — Sätt upp ett repo med CI/CD

Ni skapar ett eget GitHub-repository och konfigurerar ett GitHub Actions-workflow som:

- verifierar en färdig Python-applikation
- bygger en Docker-image
- publicerar imagen till GitHub Container Registry

**Beräknad tid:** cirka 120 minuter.

Följ instruktionerna i [`del-1/README.md`](del-1/README.md).

### Del 2 — Kubernetes: Försök få ner JensenStore

Ni arbetar med en färdig, separat applikation för att undersöka:

- Pods, Deployments och Services
- repliker och desired state
- self-healing och high availability
- skalning, rolling updates och rollback

**Beräknad tid:** cirka 2,5 timmar.

Följ instruktionerna i [`del-2/README.md`](del-2/README.md).

## Delarna är fristående

Ni behöver **inte** genomföra del 1 för att börja med del 2.

Del 1 använder en liten applikation för att fokusera på repo, CI/CD och leverans till ett container registry. Del 2 har en separat, färdig applikation som är anpassad för att visualisera Pods, lastbalansering och self-healing.

Det innebär att alla kan börja del 2 från samma fungerande utgångsläge, även om de inte hann slutföra del 1.

## Struktur

```text
jensen-devops-exercise/
├── README.md
├── del-1/
│   ├── README.md
│   ├── .github/workflows/ci.yml
│   ├── .dockerignore
│   ├── Dockerfile
│   ├── app.py
│   ├── requirements.txt
│   └── test_app.py
└── del-2/
    ├── README.md
    ├── app/
    ├── k8s/
    └── scripts/
```

## Förberedelser

För båda delarna behöver ni:

- Git
- Docker Desktop eller Docker Engine
- terminal och kodeditor

Del 1 kräver dessutom ett GitHub-konto. Del 2 kräver `kubectl` och ett lokalt Kubernetes-kluster.

Kontrollera respektive dels README innan ni börjar.

## Windows

Windows stöds. Rekommenderad miljö är:

- Windows 10 eller 11
- PowerShell
- Git for Windows
- Docker Desktop med WSL 2-backend
- Docker Desktop Kubernetes eller Minikube

Ni behöver inte använda WSL eller Git Bash för övningens huvudmoment. Alla nödvändiga Git-, Docker- och Kubernetes-kommandon fungerar i PowerShell.

Några kommandon skiljer sig:

| macOS/Linux | Windows PowerShell |
| --- | --- |
| `python -m pip ...` | `py -m pip ...` |
| `python -m pytest ...` | `py -m pytest ...` |
| `curl ...` | `curl.exe ...` |

Filerna i `del-2/scripts` är bash-hjälpskript. De är valfria och kräver Git Bash eller WSL på Windows. Samtliga kommandon som behövs finns också utskrivna direkt i `del-2/README.md` och kan köras i PowerShell.
