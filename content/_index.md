---
title: 'Ectopass'
layout: hextra-home
params:
  width: wide
---

{{< hextra/hero-container image="static/logov2.png" imageWidth=550 >}}

<div class="hx:mt-6 hx:mb-6">
{{< hextra/hero-headline style="text-shadow:1px 1px 100px #639d62" >}}
  Quickly find Spectre gadgets
{{< /hextra/hero-headline >}}
</div>

<div class="hx:mb-12">
{{< hextra/hero-subtitle >}}
  Ectopass scans your code and detects if it contains Spectre-V1 vulnerabilities.
{{< /hextra/hero-subtitle >}}
</div>

<div class="hx:mb-10">
{{< hextra/hero-button text="Get a license" link="licensing" >}}
{{< hextra/hero-button text="Documentation" link="docs" style="margin-left:10px; background-color: transparent; border: 2px solid white"  >}}
</div>

{{< /hextra/hero-container >}}

{{< hextra/feature-grid cols=3 >}}
  {{< hextra/feature-card
    icon="fast-forward"
    title="Fast"
    subtitle="Relies on  Control Flow Graphs to analyze large files quickly. Does not perform symbolic execution. Scale to the Linux kernel!"
    link="showcase/linux"
    style="background: radial-gradient(ellipse at 100% 100%,rgba(99,157,98,0.25),hsla(0,0%,100%,0));"
    >}}
  {{< hextra/feature-card
    icon="desktop-computer"
    title="Easy CLI usage"
    subtitle="Execute it directly from the terminal. Strong defaults to find gadgets with no configuration. Try it below!"
    style="background: radial-gradient(ellipse at 50% 100%,rgba(99,157,98,0.25),hsla(0,0%,100%,0));"
    >}}
  {{< hextra/feature-card
    icon="sparkles"
    title="Configurable"
    subtitle="Get more precise results and reduce false positives by adapting the analysis to your software and hardware."
    style="background: radial-gradient(ellipse at 0% 100%,rgba(99,157,98,0.25),hsla(0,0%,100%,0));"
    >}}
  {{< hextra/feature-card
    icon="eye-off"
    title="Language agnostic"
    subtitle="Works with all languages compilable to LLVM IR: C, C++, Rust, Swift, etc..."
    style="background: radial-gradient(ellipse at 100% 0%,rgba(99,157,98,0.25),hsla(0,0%,100%,0));"
    >}}
  {{< hextra/feature-card
    icon="collection"
    title="CI friendly"
    subtitle="Easily deploy on your CI server to detect Spectre gadgets before you merge PRs."
    style="background: radial-gradient(ellipse at 50% 0%,rgba(99,157,98,0.25),hsla(0,0%,100%,0));"
    >}}
  {{< hextra/feature-card
    icon="document-text"
    title="Simple licensing model"
    subtitle="Unlimited use of the tool per project, per year. Evaluation license available."
    link="licensing"
    style="background: radial-gradient(ellipse at 0% 0%,rgba(99,157,98,0.25),hsla(0,0%,100%,0));"
    >}}
{{< /hextra/feature-grid >}}

{{< playground >}}
