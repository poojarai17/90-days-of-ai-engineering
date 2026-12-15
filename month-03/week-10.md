# Week 10: Cloud and deployment

Resource: https://docs.docker.com/get-started/

## Day 64: Docker images

### Topic-specific learning resources
- [Docker images and layers](https://docs.docker.com/get-started/docker-concepts/building-images/understanding-image-layers/)
- [Multi-stage builds](https://docs.docker.com/build/building/multi-stage/)
- [Dependency pinning](https://pip.pypa.io/en/stable/topics/repeatable-installs/)

### Senior interview-derived learning objectives
- [ ] Docker layers, multi-stage build, dependency pinning
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating docker images; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-64: docker images`

## Day 65: Compose services

### Topic-specific learning resources
- [Compose](https://docs.docker.com/compose/)
- [Health checks and shutdown](https://docs.docker.com/reference/dockerfile/)
- [Secrets](https://docs.docker.com/compose/how-tos/use-secrets/)

### Senior interview-derived learning objectives
- [ ] Compose, health checks, secrets, graceful shutdown
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating compose services; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-65: compose services`

## Day 66: Kubernetes basics

### Topic-specific learning resources
- [Pods and services](https://kubernetes.io/docs/concepts/workloads/pods/)
- [Services](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Autoscaling](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)
- [Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)

### Senior interview-derived learning objectives
- [ ] Kubernetes pods, services, autoscaling, probes
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating kubernetes basics; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-66: kubernetes basics`

## Day 67: Cloud GPU and distributed inference

### Topic-specific learning resources
- [GPU scheduling](https://kubernetes.io/docs/tasks/manage-gpus/scheduling-gpus/)
- [Data and model parallelism](https://pytorch.org/tutorials/distributed/home.html)
- [Distributed serving](https://docs.vllm.ai/)

### Senior interview-derived learning objectives
- [ ] GPU scheduling, data/model parallelism, serving queues
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating cloud gpu and distributed inference; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-67: cloud gpu and distributed inference`

## Day 68: GitHub Actions CI/CD

### Topic-specific learning resources
- [GitHub Actions](https://docs.github.com/en/actions)
- [Model registry](https://mlflow.org/docs/latest/ml/model-registry/)
- [Canary rollout](https://sre.google/workbook/canarying-releases/)
- [Shadow deployment](https://docs.aws.amazon.com/sagemaker/latest/dg/shadow-tests.html)

### Senior interview-derived learning objectives
- [ ] CI/CD, model registry, canary and shadow rollout
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating github actions ci/cd; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-68: github actions ci/cd`

## Day 69: Monitoring and rollback

### Topic-specific learning resources
- [Drift](https://docs.evidentlyai.com/)
- [SLOs](https://sre.google/workbook/implementing-slos/)
- [Rollback](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Alerting](https://prometheus.io/docs/alerting/latest/overview/)

### Senior interview-derived learning objectives
- [ ] Drift, SLOs, rollback, alerting
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating monitoring and rollback; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-69: monitoring and rollback`

## Day 70: Deploy and review

### Topic-specific learning resources
- [Serving design](https://docs.vllm.ai/)
- [Packaging and pyproject](https://packaging.python.org/en/latest/tutorials/packaging-projects/)
- [CI tests](https://docs.github.com/en/actions)
- [Rollback practice](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)

### Senior interview-derived learning objectives
- [ ] Mock: design low-latency model serving
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Review the week's work, run tests and record gaps.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-70: deploy and review`

## Interview preparation: Deployment

- [ ] Oral questions: Explain dependency pinning, virtual environments, packaging, health checks and graceful shutdown.
- [ ] Coding exercise: Create pyproject.toml, reproducible environment and CI tests; demonstrate rollback.
- [ ] Weekly mock: 15 minutes oral questions, 30 minutes independent coding, 15 minutes review. Score correctness, complexity, testing and explanation out of 5 each; target 16/20 before moving on.
- Reference: https://packaging.python.org/
