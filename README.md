## Hi there 👋

# Anton Pechenin
AI Infrastructure Engineer focused on inference infrastructure, ML platform runtime, and workflow orchestration.

Kubeflow member and OSS contributor. I work on backend/runtime architecture, reliability, execution semantics, and performance for ML workflow systems. 

## OSS
### Kubeflow Pipelines

Selected merged work:
  - [#12023](https://github.com/kubeflow/pipelines/pull/12023) - central driver architecture proposal based on Argo Workflows Agent
  - [#12010](https://github.com/kubeflow/pipelines/pull/12010) - API server gRPC metrics and execution spec reporting optimization
  - [#12610](https://github.com/kubeflow/pipelines/pull/12610) - recurring runs queue throughput optimization
  - [#12648](https://github.com/kubeflow/pipelines/pull/12648) - reconciliation bug fix
  - [#11673](https://github.com/kubeflow/pipelines/pull/11673) - execution-level retry fix for Argo backend
  - [#11585](https://github.com/kubeflow/pipelines/pull/11585) - run retry fix for Argo
  - [#11925](https://github.com/kubeflow/pipelines/pull/11925) - launcher executor input parameter fix

### Argo Workflows

- [#16075](https://github.com/argoproj/argo-workflows/pull/16075) - WorkflowTaskSets size reduction for large workflows
- [#15440](https://github.com/argoproj/argo-workflows/pull/15440) - Configure the executor plugin at the workflow level


### NVIDIA Dynamo / AIPerf
- [#994](https://github.com/ai-dynamo/aiperf/pull/994) - Socket buffer fallback for macOS compatibility
- [#1153](https://github.com/ai-dynamo/aiperf/pull/1153) - Support SGLang Speculative Decoding Metrics
  

### In Progress SGLang
- [#55670](https://github.com/sgl-project/sglang/pull/55670) - speculative decoding fix: Pass projected MTP input to the draft prefill graph
- [#31193](https://github.com/sgl-project/sglang/pull/31193) - Prevents SGLang server failure mode caused by unbounded Prometheus metric cardinality
- [#36112](https://github.com/sgl-project/sglang/pull/55087) - Prototype native MTP integration for Qwen3-Next, sharing target-model embeddings and LM head

  
## Publications

- [Moving Logic Out of Pods: Extending the Argo Workflows Controller](https://hackernoon.com/moving-logic-out-of-pods-extending-the-argo-workflows-controller)

## Focus

- LLM inference systems
- Inference runtime optimization
- GPU performance
- Distributed runtime reliability
- Kubernetes-native workflow systems
- Backend architecture

