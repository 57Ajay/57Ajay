<a href="https://dev.upajay.xyz/"><img src="./assets/profile-header.svg" width="100%" alt="Ajay Upadhyay — AI &amp; Backend Engineer" /></a>

<p align="center">
  <a href="https://dev.upajay.xyz/"><strong>Portfolio</strong></a> &nbsp; · &nbsp;
  <a href="https://dev.upajay.xyz/Ajay_Upadhyay_Resume.pdf">Résumé</a> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/upajay/">LinkedIn</a> &nbsp; · &nbsp;
  <a href="mailto:57ajay.u@gmail.com">Email</a>
</p>

I built the AI systems behind **CabsWale**, a platform with **500K+ users**. I also led the move to Google Kubernetes Engine and managed deployments, autoscaling, and monitoring.

- **[Suvidha](https://dev.upajay.xyz/#work/suvidha)** — My browser agents completed **1M+ tasks**, including filing border taxes and paying traffic fines. Handling time fell from **10 minutes to under 2½ minutes** per task.
- **[Raahi](https://dev.upajay.xyz/#work/raahi)** — I built a Hindi and Hinglish voice assistant with LiveKit and Gemini. It guides users through Suvidha, answers questions, opens tickets, and helps book trips.
- **Support automation** — Combining browser automation with fine-tuned language models helped our team resolve tickets in **10–15 minutes**, down from **1–2 days**.

### OpenTelemetry

I write Go for the OpenTelemetry Collector. My [13 merged pull requests](https://github.com/search?q=org%3Aopen-telemetry+is%3Apr+is%3Amerged+author%3A57Ajay&type=pullrequests) include [Kafka connection timeouts](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/52040) and [custom gRPC user agents](https://github.com/open-telemetry/opentelemetry-collector/pull/14699).

I added [`Coalesce`](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/46862) to pick the first non-null value when services use different names for the same attribute.

```
Coalesce([attributes["user.id"], attributes["enduser.id"], "unknown"])
```

### Selected projects

| Repository | What I built |
| --- | --- |
| [**relay.go**](https://github.com/57Ajay/relay.go) | A Go pipeline that prevents duplicate PostgreSQL updates when Kafka redelivers an event. |
| [**Teach-Once**](https://github.com/57Ajay/teachOnce) | Browser automation that learns from one demonstration. On the [demo task](https://youtu.be/pElnxe50ADQ), each replay took about a second with no model calls. |
| [**tinyvllm**](https://github.com/57Ajay/tinyvllm) | An LLM inference engine in Python and PyTorch with continuous batching, a paged KV cache, and Triton attention kernels. |
| [**tinytorch.rs**](https://github.com/57Ajay/tinytorch.rs) | A neural network library in Rust. My digit classifier reached **97.68%** accuracy on the MNIST test set in five epochs. |

<details>
<summary>GitHub activity</summary>
<br />
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/57Ajay/57Ajay/HEAD/assets/stats-dark.svg" />
  <img src="./assets/stats-light.svg" alt="GitHub activity for 57Ajay" />
</picture>
</details>

---

Based in India · Open to remote work and relocation

**[Start a freelance project →](https://dev.upajay.xyz/#contact)** &nbsp; · &nbsp; **[Discuss a full-time role →](https://dev.upajay.xyz/#hiring)**
