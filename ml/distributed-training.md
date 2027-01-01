# Distributed training across multiple GPUs

With standard **Distributed Data Parallel (DDP)** training, each GPU holds a full copy of the model parameters, gradients and optimizer state. For Adam, the optimizer state includes estimates of the first and second moments of the gradients.

## How ZeRO partitions data across GPUs

The **Zero Redundancy Optimizer (ZeRO)** reduces duplication in stages. Each stage partitions one more component across GPUs and keeps the partitions from earlier stages.

| Training strategy | Optimizer state | Gradients | Model parameters |
| --- | --- | --- | --- |
| DDP | Full copy | Full copy | Full copy |
| ZeRO Stage 1 | Shard | Full copy | Full copy |
| ZeRO Stage 2 | Shard | Shard | Full copy |
| ZeRO Stage 3 | Shard | Shard | Shard |

The table shows what each GPU stores between computations. Individual operations may temporarily require more memory.

## How FSDP works

With full sharding enabled, PyTorch’s **Fully Sharded Data Parallel (FSDP)** works much like ZeRO Stage 3. Each GPU stores a shard of the model parameters, gradients and optimizer state.

Before computing a block in the forward or backward pass, the GPUs gather the parameters needed for that block. Once the computation finishes, each GPU can release its full copy of the block’s parameters.

This makes it possible to train models that exceed the memory of a single GPU. FSDP supports PyTorch’s dynamic computation graphs and training across multiple nodes.
