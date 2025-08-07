# 🧨 Echo Slam into Kubernetes: A Dota 2 Learning Project

Welcome to the **Dota Kubernetes Arena**, where Earthshaker isn't just a hero — he's a Pod. This project turns **learning Kubernetes** into a game-like simulation of the **$6 million Echo Slam** from The International 5.

## ⚔️ What Is This?
This is a **fun and fully self-contained Kubernetes mini-game** that teaches you:
- Namespaces 🗂️
- Pods 🌀
- Jobs ⏱️
- RBAC 🔐
- Labels & Selectors 🎯
- Working with `kubectl` 🛠️

All while simulating one of the most epic plays in esports history.

## 🕹️ Components
| Kubernetes Object         | Dota 2 Role                          |
|---------------------------|--------------------------------------|
| Namespace                 | The battlefield                     |
| Earthshaker Pod           | The hero waiting to Echo Slam       |
| Enemy Hero Pods           | SF, Drow, Lion, VS, Witch Doctor     |
| Creep Wave Job            | A burst of 5 enemy minions          |
| ServiceAccount + RBAC     | Earthshaker's permission to delete  |
| Echo Slam Job             | The spell cast that wipes them all  |

## 🚀 How to Play
Make sure you have a Kubernetes cluster running (e.g., Minikube).

```bash
# 1. Clone the repo
git clone https://github.com/Dillon-Barry/dota-k8s-echo-slam.git
cd dota-k8s-echo-slam

# 2. Apply all resources
kubectl apply -f .

# 3. Watch the creeps and heroes spawn
kubectl get pods -n dota-battle

# 4. Trigger the slam (if not already triggered)
kubectl delete job echo-slam -n dota-battle || true
kubectl apply -f echo-slam-job.yaml

# 5. Watch the slam unfold
kubectl logs job/echo-slam -n dota-battle
```

You should see logs like:
```
Detecting enemies...
Executing slam...
🌋 Earthshaker casts ECHO SLAM!!!
💥 Slam complete.
```

## 🔁 Replaying the Slam
Want to do it again?
```bash
# Recreate the creeps and heroes
kubectl apply -f creepwave.yaml
kubectl apply -f enemyheroes.yaml

# Re-run the slam
kubectl delete job echo-slam -n dota-battle
kubectl apply -f echo-slam-job.yaml
```

## 🧠 Why This Helps
Kubernetes can be dry. This makes it **visual**, **tangible**, and **relatable**. You'll never forget what a `Job` does after you've used one to wipe out five enemy heroes.

## 👏 Inspired By
- [The $65 Million Echo Slam](https://www.youtube.com/watch?v=3ElXGllTpp0)

---

> Made with 💥 by Dota fans for DevOps warriors. GLHF!