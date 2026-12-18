# Huanbo Xu

I’m a final-year undergraduate in Electronic and Information Engineering at UESTC and the University of Glasgow. At UESTC’s Robotics Research Center, I study adaptive control for lower-limb exoskeletons under the guidance of Professor Zhinan Peng. I test controllers in MuJoCo and build [AI4Snow](https://gem-dot.github.io/snow.html), a video coaching agent for snowboarders.

My research interests are **learning-based robot control**, **simulation and evaluation infrastructure for embodied AI**, and **domain-specific AI agents**.

[Academic homepage](https://gem-dot.github.io/) · [CV](https://gem-dot.github.io/Huanbo-Xu-CV.pdf) · [Email](mailto:huanboxu2026@163.com)

[Robotics](#academic-research) · [Papers](#first-author-papers) · [Community projects](#community-projects) · [Sports vision](#sports-vision)

## Academic research

<a name="robot-control"></a>

### [Exoskeleton simulation and controller evaluation](https://github.com/gem-dot/Bilateral-Exoskeleton-Control)

How should an exoskeleton respond as a person starts to move? I began by using simulated muscle activation to adjust joint stiffness. I then combined muscle activity with delayed foot pressure to estimate intent and explored how a differential game could balance tracking and interaction forces.

To evaluate the original event-triggered controller during walking, I ported it from MATLAB to a bilateral exoskeleton in MuJoCo. The two runs below use the same 22-muscle MyoAssist model. I track joint motion, cuff forces and the timing of each policy update.

[![Two simulated walks with zero torque on the left and bilateral assistance on the right](https://gem-dot.github.io/assets/compare.jpg)](https://gem-dot.github.io/walk.html)

[Control algorithm](https://github.com/gem-dot/Bilateral-Exoskeleton-Control#control-algorithm) · [Simulation platform](https://github.com/gem-dot/Bilateral-Exoskeleton-Control#simulation-platform) · [Evaluation](https://github.com/gem-dot/Bilateral-Exoskeleton-Control#simulation-results) · [Watch both runs](https://gem-dot.github.io/walk.html)

### First-author papers

The three papers below report results from this project.

<table>
<tr>
<td width="28%" align="center"><a href="https://github.com/gem-dot/YAC-2026-Event-Triggered-ADP"><img src="https://gem-dot.github.io/assets/yac-thumb.png" alt="YAC control architecture" width="250"></a></td>
<td><strong><a href="https://github.com/gem-dot/YAC-2026-Event-Triggered-ADP">sEMG-Driven Intention Injection for Human-Robot Interaction Control of Lower-Limb Exoskeletons via Event-Triggered Adaptive Dynamic Programming</a></strong><br><br>2026 41st Youth Academic Annual Conference of Chinese Association of Automation (YAC)<br><strong>Published</strong><br><br><a href="https://gem-dot.github.io/assets/yac-manuscript.pdf">Paper PDF</a> · <a href="https://doi.org/10.1109/YAC71005.2026.11616224">DOI</a> · <a href="https://github.com/gem-dot/YAC-2026-Event-Triggered-ADP">Figures &amp; results</a> · <a href="https://github.com/gem-dot/YAC-2026-Event-Triggered-ADP/blob/main/citation.bib">BibTeX</a></td>
</tr>
<tr>
<td width="28%" align="center"><a href="https://github.com/gem-dot/ROBIO-2026-Bayesian-Fusion"><img src="https://gem-dot.github.io/assets/robio-thumb.png" alt="ROBIO control architecture" width="250"></a></td>
<td><strong><a href="https://github.com/gem-dot/ROBIO-2026-Bayesian-Fusion">Intention-Aware Impedance Tracking Control of Lower-Limb Exoskeletons Using Asynchronous Bayesian Fusion</a></strong><br><br>2026 IEEE International Conference on Robotics and Biomimetics (ROBIO)<br><strong>Accepted · Poster 18-6</strong><br><br><a href="https://gem-dot.github.io/assets/robio-manuscript.pdf">Paper PDF</a> · <a href="https://github.com/gem-dot/ROBIO-2026-Bayesian-Fusion">Figures &amp; results</a> · <a href="https://github.com/gem-dot/ROBIO-2026-Bayesian-Fusion/blob/main/citation.bib">BibTeX</a></td>
</tr>
<tr>
<td width="28%" align="center"><a href="https://github.com/gem-dot/ISCOA-2026-Differential-Games"><img src="https://raw.githubusercontent.com/gem-dot/ISCOA-2026-Differential-Games/main/figures/poster.png" alt="ISCOA conference poster" width="250"></a></td>
<td><strong><a href="https://github.com/gem-dot/ISCOA-2026-Differential-Games">Multimodel Fusion Control via Differential Games for Lower Limb Exoskeletons with sEMG Intention Information</a></strong><br><br>2026 International Conference on Intelligent System Control, Optimization and Applications (ISCOA)<br><strong>Accepted · Best Poster Award</strong><br><br><a href="https://gem-dot.github.io/assets/iscoa-manuscript.pdf">Paper PDF</a> · <a href="https://gem-dot.github.io/assets/iscoa-poster.pdf">Poster PDF</a> · <a href="https://github.com/gem-dot/ISCOA-2026-Differential-Games">Figures &amp; results</a> · <a href="https://github.com/gem-dot/ISCOA-2026-Differential-Games/blob/main/citation.bib">BibTeX</a></td>
</tr>
</table>

## Community projects

### [AI4Snow · Conversational snowboard coaching](https://github.com/gem-dot/ai4snow-demo)

On the chairlift, you replay the same two seconds. *Why did that turn feel so smooth?*

I’d love to build an open-source community around AI4Snow so you can get free feedback on a phone video and step off the lift with one thing you can’t wait to try.

[![Snowboard tracking, pose and turn timing](https://gem-dot.github.io/assets/snow.jpg)](https://gem-dot.github.io/snow.html)

[Replay seven turns](https://gem-dot.github.io/snow.html) · [Coaching session](https://github.com/gem-dot/ai4snow-demo#demo) · [System architecture](https://github.com/gem-dot/ai4snow-demo#system-architecture) · [Community vision](https://github.com/gem-dot/ai4snow-demo#community-vision)

**UESTC Ski Association** · 1,500+ members<br>
Founder (2024) · Vice President (2024–25) · President (2025–26)

## Sports vision

**[Single-player football analysis](https://gem-dot.github.io/football.html)** · Follow the ball and the player together, then replay the frame where each touch occurs.
