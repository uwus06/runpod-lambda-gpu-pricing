# RunPod vs Lambda: Which GPU Cloud Is Cheaper? Per-GPU Prices, Billing Rules, Serverless and Clusters Compared

RunPod and Lambda both rent NVIDIA GPUs by the hour, but they're shaped around different jobs. If your work is bursty inference, short experiments, or consumer-GPU generation, RunPod is cheaper on most shared cards and bills by the second. If you're training continuously on a fixed 8-GPU machine or want a reserved 16–512 GPU InfiniBand cluster for weeks, Lambda's whole-VM model is the better fit, and its B200 instance currently undercuts RunPod's Secure Cloud rate.

> **Quick picks:** Spiky inference traffic, consumer cards (RTX 4090/5090), or short jobs where idle time matters → RunPod. Long, steady training on H100/B200 machines, or reserved multi-node clusters with InfiniBand → Lambda. On the flagship 8xH100 box, RunPod Community Cloud ran $215.20 for a 10-hour job vs $367.20 on Lambda, verified December 6, 2026. 👉 [check RunPod's current per-GPU prices](https://runpod.io/pricing?ref=9vs4cwnv)

## What each platform actually sells

RunPod is a containerized GPU cloud. You launch Pods (container instances from a template or your own Docker image), pick between **Secure Cloud** (partner data centers) and **Community Cloud** (vetted third-party hosts at lower prices), and can also use Serverless endpoints that scale to zero, plus Instant Clusters for multi-node work. Its pricing page lists 30+ regions across North America, Europe, and Asia. Billing is per second on a prepaid credit balance.

Lambda rents whole virtual machines through its On-Demand Cloud: 1, 2, 4, or 8-GPU instances running Ubuntu with Lambda Stack preinstalled (NVIDIA drivers, CUDA, PyTorch, TensorFlow, JAX, JupyterLab), self-serve on a first-come basis. For larger jobs it sells 1-Click Clusters from 16 up to 2,000+ GPUs on reserved terms. Lambda is US-centric on regions and leans enterprise, with sales-led pricing for clusters.

| Product | What you get | How you pay |
| --- | --- | --- |
| RunPod Pods (Secure Cloud) | Container instances, 1–8 GPUs, your own Docker image | Per second, prepaid credit |
| RunPod Pods (Community Cloud) | Same, on vetted third-party hosts, lowest platform prices | Per second, prepaid credit |
| RunPod Serverless | Endpoints that autoscale from zero, nothing billed while idle | Per second while processing; Public Endpoints per request |
| RunPod Instant Clusters | 2–8 nodes (16–64 GPUs) on demand | Per second |
| Lambda On-Demand | Fixed 1/2/4/8-GPU VMs, Lambda Stack preinstalled | Per-minute increments, weekly invoices |
| Lambda 1-Click Clusters | 16–2,000+ GPUs, InfiniBand, reserved 2 weeks to 1 year | Weekly reservation by invoice |
| Lambda Inference API | Hosted popular open models | Per token |

RunPod rows link here: Pods and the full GPU catalog at 👉 [browse RunPod's GPU catalog and launch a Pod](https://runpod.io/product/cloud-gpus?ref=9vs4cwnv), clusters at 👉 [see RunPod's cluster options and rates](https://runpod.io/product/clusters?ref=9vs4cwnv).

## Per-GPU prices, with dates attached

Both platforms move their rates monthly, so every number below carries its verification date. Treat these as a snapshot and confirm on the checkout page before you commit.

| GPU (on-demand, per GPU-hour, USD) | RunPod Secure | RunPod Community | Lambda | Verified |
| --- | --- | --- | --- | --- |
| H100 SXM (8-GPU machine) | $4.39 | $2.69 | $4.59 | Dec 6, 2026 |
| H100 PCIe | $2.89 | from $1.99 | $3.29 | Nov 3, 2026 |
| B200 (8-GPU machine) | $7.99–8.99 | $5.98 | $7.69 | Nov 3 / Dec 6, 2026 |
| A100 SXM 80GB | $1.79 | $1.39 | $3.19 | Nov 3, 2026 |
| RTX A6000 48GB | $0.59 | $0.33 | $1.09 | Nov 3, 2026 |
| RTX 4090 24GB | $0.89 | $0.34 | not offered | Nov 3, 2026 |

A few things worth pulling out of that table:

- **H100 PCIe and A100 favor RunPod on both tiers.** The gap on A100 80GB is sizable: $1.79 vs Lambda's $3.19 on its current pricing page. Note Lambda's price bundles a fixed machine (its 1xH100 SXM comes with 26 vCPUs, 225 GiB RAM, and 2.75 TiB SSD), so compare whole machines, not just the GPU line.
- **B200 has flipped depending on the month.** In September and October, Lambda ($6.69–6.99) was cheaper than or level with RunPod Secure ($7.99). By December 6, Lambda listed $7.69 against RunPod Secure's $8.99. RunPod Community stayed lowest at $5.98 in the November snapshot. If B200 is your card, check both pricing pages the day you book.
- **On the December 6 check, RunPod Secure beat Lambda's 8xH100 rate** ($4.39 vs $4.59), and Community Cloud beat both by a wide margin.
- **Consumer and workstation cards are a RunPod monopoly** as of November 3, 2026. Lambda's public page lists only data center GPUs (B200, H100, A100, GH200, A10, A6000, Quadro RTX 6000, V100). RunPod's Community tier had the RTX 5090 at $0.69/hr, RTX 3090 at $0.22/hr, L40S at $0.79/hr, L4 at $0.44/hr, RTX Pro 6000 at $1.69/hr, and B300 at $6.94/hr. For image and video generation, where 24GB is often enough, that's the whole decision.

## Billing: per-second prepaid vs per-minute invoiced

The billing models differ in ways that matter more than the headline rates for some workloads.

RunPod bills Pods, storage, and clusters by the second from a prepaid balance. You need at least one hour's worth of credit to start an on-demand Pod. You can stop a Pod and its volume disk survives; a network volume survives even if the Pod is deleted. Network volumes cost $0.07/GB/month under 1 TB and $0.05/GB/month above it.

Lambda bills instances in one-minute increments, from the moment the instance launches and passes health checks until you terminate it. Its docs say you're billed whether you use the machine or not, and invoices arrive weekly. For a job running for days, per-second vs per-minute is irrelevant. For a 20-minute job, per-second billing avoids paying for the partial minutes that pad a short session.

Here's the concrete math on the flagship box, verified December 6, 2026. A single 8xH100 training run of 10 hours costs **$215.20 on RunPod Community Cloud**, $351.20 on RunPod Secure Cloud, and $367.20 on Lambda's 8xH100 instance ($4.59/GPU-hour). Over a month of continuous running, that spread becomes thousands of dollars, though you should weigh what each price includes: Lambda's rate covers the full 208 vCPU / 1,800 GiB RAM / 22 TiB SSD machine with the stack preinstalled, and Lambda charges no egress fees (neither platform does).

## The rules you only find in the docs

These are the details that cause surprise bills or lost data, and neither platform's marketing page leads with them.

**RunPod's spend limit and zero-balance behavior.** The default consumption cap is $80/hour. A 16-GPU cluster at $76.64/hour squeaks under it; a 24-GPU setup at $114.96/hour will get blocked unless you contact support to raise the limit first. And when your prepaid balance hits $0, Pods stop: Pods with a network volume keep their data, but Pods without one are terminated and their data is unrecoverable. Fund the account generously before a long run, and put anything you care about on a network volume.

**Lambda's no-stop policy.** Lambda instances can only be launched, restarted, or terminated. There's no stop-and-resume, so a paused job keeps billing unless you terminate and lose the machine. Lambda's own docs recommend containerizing your environment and backing up important data. Also, a filesystem must be attached when the instance launches and cannot be added later, so create one before your first long run.

**Capacity and reliability.** Lambda's self-serve instances are first-come, first-served, and specific models can queue at peak. RunPod's Community Cloud runs on third-party hosts with reliability labeled "Variable," and it has stopped accepting new hosts. If you need guaranteed single-tenant isolation, Secure Cloud (or Lambda) is the safer tier. Neither platform offers spot or preemptible instances; RunPod states its on-demand Pods cannot be displaced by another customer, and offers 6-month and 1-year savings plans to lower the rate without that risk.

## Inference and bursty workloads: only one of them has serverless

This is the sharpest product-line difference between the two. RunPod has a native Serverless product: your model runs as an endpoint, autoscales from zero when requests arrive, and bills per second only while processing. Listed rates as of November 3 included $0.75/hour for a 24GB GPU and $2.72/hour for an A100, with H100-class capacity around a $4.79/hour equivalent. There are also Public Endpoints for popular models billed per request, which makes sense for a side project or a product still finding users, because you never pay to keep a GPU warm for traffic that hasn't arrived.

Lambda has no serverless GPU tier. Its inference answer is a per-token Inference API for popular open models. That works if you want hosted models with no instance management, but if you need your own container, custom scaling behavior, or autoscaling from zero on your own weights, Lambda doesn't have that product.

## Multi-node training: reserved InfiniBand fabric vs instant clusters

Lambda's 1-Click Clusters run 16 to 512 H100 or B200 GPUs (larger, up to 2,000+, through sales) on NVIDIA Quantum-2 400 Gb/s InfiniBand with GPUDirect RDMA at up to 3200 Gb/s. Each cluster includes three management nodes with Lambda Stack, NCCL, and PyTorch preinstalled, so a distributed job can start without building an environment. You reserve by the week (terms from 2 weeks to 1 year) and pay an invoice within 10 days of approval. Pricing drops with size: H100 from $6.16/GPU-hour at 16 GPUs to $5.54 at 256; B200 from $9.86 at 16 to $8.87 at 256+.

RunPod's Instant Clusters are the opposite bargain: 2 to 8 nodes (16–64 GPUs) spun up on demand with no reservation, billed per second, with H100 SXM at $4.79/GPU-hour inside the cluster and 3200 Gbps networking. That cluster rate undercuts Lambda's 16-GPU H100 price by more than $1.30/GPU-hour, and RunPod also listed H200 SXM at $6.35 and A100 SXM at $2.15 for clusters. Past 8 nodes (up to 512 GPUs), you go through sales.

So for a two-week reserved job with a non-blocking fabric and a fixed invoice, Lambda is the more complete product. For a 16–64 GPU job you want to start today and tear down when done, RunPod is cheaper and faster to provision. 👉 [check RunPod's cluster pricing and availability](https://runpod.io/product/clusters?ref=9vs4cwnv)

## Who should skip each one

Skip RunPod if you want a turnkey Linux box with drivers and frameworks preinstalled and a fixed weekly invoice, and you'd rather not manage Docker images at all. Lambda gives you that in minutes. Skip Lambda if your traffic comes and goes, you need consumer GPUs or regions outside the US, or you want per-second granularity on short jobs.

A practical way to decide:

- Bursty or unpredictable inference → **RunPod Serverless**, where idle costs nothing.
- Short experiments, fine-tuning, image/video generation on RTX-class cards → **RunPod**, usually Community Cloud for the lowest rate.
- Weeks of steady training on 1–8 GPUs with a preinstalled stack → **Lambda** works well, though check RunPod Secure's rate first, since it was cheaper on 8xH100 at the December 6 check.
- Reserved 16–512 GPU InfiniBand clusters on a fixed schedule → **Lambda's 1-Click Clusters** are the more mature product.
- 16–64 GPU jobs you want on demand → **RunPod Instant Clusters** at $4.79/GPU-hour.

Before you book anywhere: pull up both pricing pages the same day, since rates have moved month to month on B200 and H100 SXM; if you go RunPod, preload enough credit for the full run plus buffer and raise the $80/hour spend limit before launching anything large. 👉 [create a RunPod account and start your first Pod](https://runpod.io?ref=9vs4cwnv)
