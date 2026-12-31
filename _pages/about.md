---
permalink: /
layout: archive
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<style>
/* Intro: research video (YouTube Short, 9:16).
   Small screens: plain blocks, bio first, then the video centered below it.
   From 769px up: two columns, bio on the left and the video at the top right. */
.intro-video { width: 200px; margin: 4px auto 28px; }
.intro-video-frame { aspect-ratio: 9 / 16; border-radius: 10px; overflow: hidden; background: #0d1015; box-shadow: 0 4px 14px rgba(0,0,0,.16); }
.intro-video-frame iframe { display: block; width: 100%; height: 100%; border: 0; }
.intro-video-cap { margin-top: 10px; font-size: 13px; line-height: 1.45; color: #5b6166; text-align: center; }
@media (min-width: 769px) {
  .intro { display: grid; grid-template-columns: minmax(0, 1fr) 200px; column-gap: 36px; align-items: start; }
  .intro-video { width: auto; margin: 6px 0 20px; }
  .intro-video-cap { text-align: left; }
}
</style>
<div class="intro">
<div class="intro-text">
<p><font size=3>
I am a Professor of <a href ="https://ece.snu.ac.kr/en" target="_blank">ECE</a> at <a href ="https://en.snu.ac.kr" target="_blank">Seoul National University</a>. I completed my Ph.D. in <a href ="https://eecs.berkeley.edu/" target="_blank">EECS</a> at <a href ="https://berkeley.edu/" target="_blank">UC Berkeley</a> in 2015 (advisor: Prof. <a href ="https://people.eecs.berkeley.edu/~tomlin/" target="_blank">Claire Tomlin</a>). I was  a postdoctoral associate in the <a href ="https://lids.mit.edu/" target="_blank">Laboratory for Information and Decision Systems</a> at <a href ="https://web.mit.edu/" target="_blank">Massachusetts Institute of Technology</a> from
2015 to 2016 (advisor: Prof. <a href ="https://asu.mit.edu/" target="_blank">Asu Ozdaglar</a>). Before joining SNU, I was an Assistant Professor of <a href ="https://minghsiehece.usc.edu/" target="_blank">EE</a> at <a href ="https://usc.edu/" target="_blank">University of Southern California</a> from 2016 to 2018.  
I study reliable and resilient decision-making under uncertainty, drawing on reinforcement learning, stochastic control, and optimization. My lab’s current work in physical AI asks what robots can infer about changing physical conditions by observing the effects of their own actions, and how that knowledge can help them act safely.
<br>
<br>
I received the 2015 Eli Jury Award and was a finalist for the Best Student Paper Award at the 55th IEEE Conference on Decision and Control (CDC).  I currently serve as an Associate Editor for the IEEE Transactions on Automatic Control and IEEE CSS Conference Editorial Board, and as Vice-Chair of the IFAC Technical Committee on Stochastic Systems.
<br>
<br>   
Erdös number: 3 (S. Shankar Sastry - Béla Bollobás - Paul Erdös)
<br>  
</font></p>
</div>
<div class="intro-video">
<div class="intro-video-frame">
<iframe src="https://www.youtube-nocookie.com/embed/yasv8R7T3u4?rel=0" width="315" height="560" title="Nobody tells this robot how heavy its payload is - PICR (Physics-Informed Causal Reasoning)" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>
<div class="intro-video-cap">
Research video: <a href="https://arxiv.org/abs/2611.19251" target="_blank">PICR</a> (physics-informed causal reasoning)<br>
<a href="https://www.youtube.com/watch?v=LeHSppWtOWE" target="_blank">Full video (16 min)</a><br>
<a href="https://www.youtube.com/@learningndecision" target="_blank">More videos on YouTube</a>
</div>
</div>
</div>

<style>
.pubs { list-style: none; margin: .4em 0 .5em 0; padding: 0; font-size: medium; }
.pubs li.pub { display: flex; align-items: flex-start; margin: 0 0 .75em 0; line-height: 1.45; }
.pub-tag { flex: 0 0 auto; min-width: 1.6em; margin: .25em .7em 0 0; padding: 0 .3em; border: 1px solid #c5c9cb; border-radius: 3px; font-size: .7em; font-weight: 600; line-height: 1.55; text-align: center; color: #5b6166; }
.pub-body { flex: 1 1 auto; min-width: 0; }
.pub-year-h { margin: 1.4em 0 .6em; padding-bottom: .15em; border-bottom: 1px solid #e3e5e6; font-size: 1.05em; font-weight: 700; }
.pub-filter { margin: .2em 0 .4em; font-size: medium; }
.pub-btn { display: inline-block; margin: 0 .35em .35em 0; padding: .1em .75em; border: 1px solid #c5c9cb; border-radius: 999px; background: #fff; color: #494e52; font: inherit; font-size: .85em; cursor: pointer; }
.pub-btn:hover { border-color: #494e52; }
.pub-btn.is-active { background: #494e52; border-color: #494e52; color: #fff; }
#pub-list[data-filter="j"] li.pub.c, #pub-list[data-filter="c"] li.pub.j { display: none; }
</style>
<hr>
<dt> <b>Publications</b><br>
<div class="pub-filter" role="group" aria-label="Filter publications">
<button type="button" class="pub-btn is-active" data-filter="all">All</button>
<button type="button" class="pub-btn" data-filter="j">Journal</button>
<button type="button" class="pub-btn" data-filter="c">Conference</button>
</div>
<div id="pub-list" data-filter="all">

<div class="pub-year" id="pub-2027">
<h3 class="pub-year-h">2027</h3>
<ul class="pubs">
<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="https://openreview.net/forum?id=PyekYqorBI" target="_blank"><b>Covering behaviors, not latents: D-optimal curricula for zero-shot reinforcement learning</b></a><br>
  Giho Kim, and Insoon Yang<br>
  <i>International Conference on Learning Representations (ICLR)</i>, 2027. [<a href="https://www.youtube.com/watch?v=HCwLeUGA92s" target="_blank">Video</a>]
</div></li>

<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="https://openreview.net/forum?id=ig2fmG2tGA" target="_blank"><b>Preconditioned sharpness-aware minimization can exploit large perturbation radii</b></a><br>
  Chanwoong Park, and Insoon Yang<br>
  <i>International Conference on Learning Representations (ICLR)</i>, 2027.
</div></li>

</ul>
</div>

<div class="pub-year" id="pub-2026">
<h3 class="pub-year-h">2026</h3>
<ul class="pubs">
<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="https://openreview.net/forum?id=i1x7979VN8" target="_blank"><b>Distributionally robust domain randomization with learned risk-sensitive dynamics samplers</b></a><br>
  Sukchul Jeong, and Insoon Yang<br>
  <i>Advances in Neural Information Processing Systems (NeurIPS)</i>, 2026. <strong>(Spotlight)</strong>
</div></li>

<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="https://openreview.net/forum?id=9H4BX9fISD" target="_blank"><b>AdaptFlow: State-anchored modulation with flow matching for offline goal-conditioned RL</b></a><br>
  Jaeseok Joo, and Insoon Yang<br>
  <i>Advances in Neural Information Processing Systems (NeurIPS)</i>, 2026.
</div></li>

<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="https://proceedings.mlr.press/v306/park26e.html" target="_blank"><b>Sharpness-aware minimization can hallucinate minimizers</b></a><br>
  Chanwoong Park, Uijeong Jang, Ernest K. Ryu, and Insoon Yang<br>
  <i>International Conference on Machine Learning (ICML)</i>, 2026. [<a href="https://www.youtube.com/watch?v=PooKKzACE54" target="_blank">Video</a>]
</div></li>

<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="https://ieeexplore.ieee.org/abstract/document/11695800" target="_blank"><b>KoopCast: Trajectory forecasting via Koopman operators</b></a><br>
  Jungjin Lee, Jaeuk Shin, Gihwan Kim, Joonho Han, and Insoon Yang<br>
  <i>IEEE International Conference on Robotics and Automation (ICRA)</i>, 2026.
</div></li>

<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="https://arxiv.org/pdf/2604.02749" target="_blank"><b>Residual-aware distributionally robust EKF: Absorbing linearization mismatch via Wasserstein ambiguity</b></a><br>
  Minhyuk Jang, Jungjin Lee, Astghik Hakobyan, Naira Hovakimyan, and Insoon Yang<br>
  <i>IEEE Conference on Decision and Control (CDC)</i>, 2026.
</div></li>

<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <b>Zero-shot generalization in LQR via D-optimal successor-feature coverage</b><br>
  Giho Kim, and Insoon Yang<br>
  <i>IEEE Conference on Decision and Control (CDC)</i>, 2026.
</div></li>

<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <b>Lookahead-gradient dynamics for Nesterov acceleration in continuous time </b><br>
  Chanwoong Park, Youngchae Cho, and Insoon Yang<br>
  <i>IEEE Conference on Decision and Control (CDC)</i>, 2026.
</div></li>

<li class="pub j"><span class="pub-tag" title="Journal">J</span><div class="pub-body">
  <a href="https://ieeexplore.ieee.org/abstract/document/11601080" target="_blank"><b>CANVAS: Competency-aware navigation assessment suite for pedestrian trajectory forecasting</b></a><br>
  Jaeuk Shin, Joon Ho Han, Gihwan Kim, Jungjin Lee, and Insoon Yang<br>
  <i>IEEE Open Journal of Control Systems</i>, 5:378-393, 2026.
</div></li>

<li class="pub j"><span class="pub-tag" title="Journal">J</span><div class="pub-body">
  <a href="https://lds-insoon.github.io/files/IJCAS26.pdf" target="_blank"><b>Physics-informed causal reasoning in physical AI: A review on modeling non-stationary environments for safety-critical control</b></a><br>
  Sung Kwon On, Sukchul Jeong, Jungjin Lee, and Insoon Yang<br>
  <i>International Journal of Control, Automation, and Systems (IJCAS)</i>, 24:726-752, 2026. <a href="https://lds-insoon.github.io/files/IJCAS26.pdf" target="_blank"><b>[PDF]</b></a>
</div></li>

</ul>
</div>

<div class="pub-year" id="pub-2025">
<h3 class="pub-year-h">2025</h3>
<ul class="pubs">
<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="https://proceedings.mlr.press/v283/kim25b.html" target="_blank"><b>Approximate Thompson sampling for learning linear quadratic regulators with O(√T) regret</b></a><br>
  Yeoneung Kim, Gihun Kim, Jiwhan Park, and Insoon Yang<br>
  <i>Learning for Dynamics and Control (L4DC)</i>, 2025. <strong>(Oral)</strong>
</div></li>

<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="https://ieeexplore.ieee.org/abstract/document/11312645" target="_blank"><b>Egocentric conformal prediction for safe and efficient navigation in dynamic cluttered environments</b></a><br>
  Jaeuk Shin, Jungjin Lee, and Insoon Yang<br>
  <i>IEEE Conference on Decision and Control (CDC)</i>, 2025.
</div></li>

<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="https://ieeexplore.ieee.org/abstract/document/11312612/" target="_blank"><b>On the steady-state distributionally robust Kalman filter</b></a><br>
  Minhyuk Jang, Astghik Hakobyan, and Insoon Yang<br>
  <i>IEEE Conference on Decision and Control (CDC)</i>, 2025.
</div></li>

<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="https://ieeexplore.ieee.org/abstract/document/11312344" target="_blank"><b>Robust continuous-time generation scheduling under power demand uncertainty: An affine decision rule approach</b></a><br>
  Youngchae Cho, Insoon Yang, and Takayuki Ishizaki<br>
  <i>IEEE Conference on Decision and Control (CDC)</i>, 2025.
</div></li>

</ul>
</div>

<div class="pub-year" id="pub-2024">
<h3 class="pub-year-h">2024</h3>
<ul class="pubs">
<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="https://proceedings.mlr.press/v242/shin24a.html" target="_blank"><b>On task-relevant loss functions in meta-reinforcement learning</b></a><br>
  Jaeuk Shin, Giho Kim, Howon Lee, Joonho Han, and Insoon Yang<br>
  <i>Learning for Dynamics and Control (L4DC)</i>, 2024.
</div></li>

<li class="pub j"><span class="pub-tag" title="Journal">J</span><div class="pub-body">
  <a href="https://ieeexplore.ieee.org/document/10509008" target="_blank"><b>Wasserstein distributionally robust control of partially observable linear stochastic systems</b></a><br>
  Astghik Hakobyan, and Insoon Yang<br>
  <i>IEEE Transactions on Automatic Control</i>, 69(9):6121-6136, 2024.
</div></li>

<li class="pub j"><span class="pub-tag" title="Journal">J</span><div class="pub-body">
  <a href="https://ieeexplore.ieee.org/document/10239211" target="_blank"><b>Control of fab lifters via deep reinforcement learning: A semi-MDP approach</b></a><br>
  Giho Kim, Jaeuk Shin, Gihun Kim, Joonrak Kim, and Insoon Yang<br>
  <i>IEEE Transactions on Automation Science and Engineering</i>, 21(4):5136-5148, 2024.
</div></li>

<li class="pub j"><span class="pub-tag" title="Journal">J</span><div class="pub-body">
  <a href="https://ieeexplore.ieee.org/document/10415511" target="_blank"><b>Risk-aware Wasserstein distributionally robust control of vessels in natural waterways</b></a><br>
  Juan Moreno Nadales, Astghik Hakobyan, <a href="https://grupo.us.es/gepoc/en/member/?id=3" target="_blank">David Munoz de la Pena</a>, <a href="https://grupo.us.es/gepoc/en/member/?id=2" target="_blank">Daniel Limon</a>, and Insoon Yang<br>
  <i>IEEE Transactions on Control Systems Technology</i>, 32(4):1471-1478, 2024.
</div></li>

<li class="pub j"><span class="pub-tag" title="Journal">J</span><div class="pub-body">
  <a href="https://ieeexplore.ieee.org/document/10540067" target="_blank"><b>Multiparametric analysis of multi-task Markov decision processes: Structure, invariance, and reducibility</b></a><br>
  Jaeuk Shin, and Insoon Yang<br>
  <i>IEEE Control Systems Letters</i>, 8:928-933, 2024. (Selected for presentation at CDC 24)
</div></li>

<li class="pub j"><span class="pub-tag" title="Journal">J</span><div class="pub-body">
  <a href="https://ieeexplore.ieee.org/document/10534845" target="_blank"><b>Wasserstein distributionally robust regret minimization</b></a><br>
  Youngchae Cho, and Insoon Yang<br>
  <i>IEEE Control Systems Letters</i>, 8:820-825, 2024. (Selected for presentation at CDC 24)
</div></li>

<li class="pub j"><span class="pub-tag" title="Journal">J</span><div class="pub-body">
  <a href="https://www.sciencedirect.com/science/article/abs/pii/S0005109824000499" target="_blank"><b>Anderson acceleration for partially observable Markov decision processes: A maximum entropy approach</b></a><br>
  Mingyu Park, Jaeuk Shin, and Insoon Yang<br>
  <i>Automatica</i>, 163:111557, 2024.
</div></li>

</ul>
</div>

<div class="pub-year" id="pub-2023">
<h3 class="pub-year-h">2023</h3>
<ul class="pubs">
<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="https://proceedings.neurips.cc/paper_files/paper/2023/hash/c70741145c2c4f1d0c2e91b98729a49a-Abstract-Conference.html" target="_blank"><b>Convergence analysis of ODE models for accelerated first-order methods via positive semidefinite kernels</b></a><br>
  Jungbin Kim, and Insoon Yang<br>
  <i>Advances in Neural Information Processing Systems (NeurIPS)</i>, 2023.
</div></li>

<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="https://proceedings.mlr.press/v202/kim23y.html" target="_blank"><b>Unifying Nesterov's accelerated gradient methods for convex and strongly convex objective functions</b></a><br>
  Jungbin Kim, and Insoon Yang<br>
  <i>International Conference on Machine Learning (ICML)</i>, 2023. <strong>(Oral)</strong>
</div></li>

<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="https://ieeexplore.ieee.org/document/10161246" target="_blank"><b>Distributionally robust optimization with unscented transform for learning-based motion control in dynamic environments</b></a><br>
  Astghik Hakobyan, and Insoon Yang<br>
  <i>IEEE International Conference on Robotics and Automation (ICRA)</i>, 2023.
</div></li>

<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="https://ieeexplore.ieee.org/document/10383596" target="_blank"><b>Data-driven stochastic optimization using upper confidence bounds: Performance guarantees and distributional robustness</b></a><br>
  Youngchae Cho, and Insoon Yang<br>
  <i>IEEE Conference on Decision and Control (CDC)</i>, 2023.
</div></li>

<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="https://ieeexplore.ieee.org/document/10384233" target="_blank"><b>On concentration bounds for Bayesian identification of linear non-Gaussian systems</b></a><br>
  Yeoneung Kim, Gihun Kim, and Insoon Yang<br>
  <i>IEEE Conference on Decision and Control (CDC)</i>, 2023.
</div></li>

<li class="pub j"><span class="pub-tag" title="Journal">J</span><div class="pub-body">
  <a href="https://ieeexplore.ieee.org/document/9760123" target="_blank"><b>Maximum entropy optimal control of continuous-time dynamical systems</b></a><br>
  Jeongho Kim, and Insoon Yang<br>
  <i>IEEE Transactions on Automatic Control</i>, 68(4):2018-2033, 2023.
</div></li>

<li class="pub j"><span class="pub-tag" title="Journal">J</span><div class="pub-body">
  <a href="https://epubs.siam.org/doi/10.1137/22M1494105" target="_blank"><b>Distributional robustness in minimax linear quadratic control with Wasserstein distance</b></a><br>
  Kihyun Kim, and Insoon Yang<br>
  <i>SIAM Journal on Control and Optimization</i>, 61(2):458-483, 2023.
</div></li>

<li class="pub j"><span class="pub-tag" title="Journal">J</span><div class="pub-body">
  <a href="https://ieeexplore.ieee.org/document/9888786" target="_blank"><b>Distributionally robust risk map for learning-based motion planning and control: A semidefinite programming approach</b></a><br>
  Astghik Hakobyan, and Insoon Yang<br>
  <i>IEEE Transactions on Robotics</i>, 39(1):718-737, 2023.
</div></li>

<li class="pub j"><span class="pub-tag" title="Journal">J</span><div class="pub-body">
  <a href="https://ieeexplore.ieee.org/document/10153787" target="_blank"><b>Distributionally robust differential dynamic programming with Wasserstein distance</b></a><br>
  Astghik Hakobyan, and Insoon Yang<br>
  <i>IEEE Control Systems Letters</i>, 7:2329-2334, 2023. (Selected for presentation at CDC 23)
</div></li>

</ul>
</div>

<div class="pub-year" id="pub-2022">
<h3 class="pub-year-h">2022</h3>
<ul class="pubs">
<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="https://proceedings.neurips.cc/paper_files/paper/2022/hash/078fa8f77ce55ef6e9cf79275b88acb0-Abstract-Conference.html" target="_blank"><b>Improved regret analysis for variance-adaptive linear bandits and horizon-free linear mixture MDPs</b></a><br>
  Yeoneung Kim, Insoon Yang, and Kwang-Sung Jun<br>
  <i>Advances in Neural Information Processing Systems (NeurIPS)</i>, 2022.
</div></li>

<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="https://proceedings.mlr.press/v162/kim22k.html" target="_blank"><b>Accelerated gradient methods for geodesically convex optimization: Tractable algorithms and convergence analysis</b></a><br>
  Jungbin Kim, and Insoon Yang<br>
  <i>International Conference on Machine Learning (ICML)</i>, 2022.
</div></li>

<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="https://ieeexplore.ieee.org/abstract/document/9992738" target="_blank"><b>Wasserstein distributionally robust control of partially observable linear systems: Tractable approximation and performance guarantee</b></a><br>
  Astghik Hakobyan, and Insoon Yang<br>
  <i>IEEE Conference on Decision and Control (CDC)</i>, 2022.
</div></li>

<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="https://ieeexplore.ieee.org/abstract/document/9992574" target="_blank"><b>On affine policies for Wasserstein distributionally robust unit commitment</b></a><br>
  Youngchae Cho, and Insoon Yang<br>
  <i>IEEE Conference on Decision and Control (CDC)</i>, 2022.
</div></li>


<li class="pub j"><span class="pub-tag" title="Journal">J</span><div class="pub-body">
  <a href="https://ieeexplore.ieee.org/document/9627809" target="_blank"><b>Risk-sensitive safety analysis using conditional value-at-risk</b></a><br>
  <a href="https://www.control.utoronto.ca/~mchapman/" target="_blank">Margaret P. Chapman</a>, <a href="https://rbonalli.github.io/" target="_blank">Riccardo Bonalli</a>, Kevin M. Smith, Insoon Yang, <a href="https://web.stanford.edu/~pavone/" target="_blank">Marco Pavone</a>, and <a href="http://people.eecs.berkeley.edu/~tomlin/" target="_blank">Claire J. Tomlin</a><br>
  <i>IEEE Transactions on Automatic Control</i>, 67(12):6521-6536, 2022.
</div></li>

<li class="pub j"><span class="pub-tag" title="Journal">J</span><div class="pub-body">
  <a href="https://ieeexplore.ieee.org/abstract/document/9547384" target="_blank"><b>Wasserstein distributionally robust motion control for collision avoidance using conditional value-at-risk</b></a><br>
  Astghik Hakobyan, and Insoon Yang<br>
  <i>IEEE Transactions on Robotics</i>, 38(2):939-957, 2022.
</div></li>


<li class="pub j"><span class="pub-tag" title="Journal">J</span><div class="pub-body">
  <a href="https://ietresearch.onlinelibrary.wiley.com/doi/full/10.1049/cth2.12329" target="_blank"><b>On representation formulas for optimal control: A Lagrangian perspective</b></a><br>
  Yeoneung Kim, and Insoon Yang<br>
  <i>IET Control Theory & Applications (CTA)</i>, 16(16):1633-1644, 2022.
</div></li>

<li class="pub j"><span class="pub-tag" title="Journal">J</span><div class="pub-body">
  <a href="https://ieeexplore.ieee.org/document/9830833" target="_blank"><b>Infusing model predictive control into meta-reinforcement learning for mobile robots in dynamic environments</b></a><br>
  Jaeuk Shin, Astghik Hakobyan, Mingyu Park, Yeoneung Kim, Gihun Kim, and Insoon Yang<br>
  <i>IEEE Robotics and Automation Letters</i>, 7(2):10065-10072, 2022. (Selected for presentation at IROS 22)
</div></li>


<li class="pub j"><span class="pub-tag" title="Journal">J</span><div class="pub-body">
  <a href="https://www.worldscientific.com/doi/10.1142/S0218202522500130" target="_blank"><b>Stochastic consensus dynamics for nonconvex optimization on the Stiefel manifold: Mean-field limit and convergence</b></a><br>
  <a href="http://www.math.snu.ac.kr/~syha/" target="_blank">Seung-Yeal Ha</a>, Myeongju Kang, Dohyun Kim, Jeongho Kim, and Insoon Yang<br>
  <i>Mathematical Models and Methods in Applied Sciences (M3AS)</i>, 32(3):533-617, 2022.
</div></li>

</ul>
</div>

<div class="pub-year" id="pub-2021">
<h3 class="pub-year-h">2021</h3>
<ul class="pubs">
<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="https://ieeexplore.ieee.org/abstract/document/9683383" target="_blank"><b>On Anderson acceleration for partially observable Markov decision processes</b></a><br>
  Melike Ermis, Mingyu Park, and Insoon Yang<br>
  <i>IEEE Conference on Decision and Control (CDC)</i>, 2021.
</div></li>

<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="https://ieeexplore.ieee.org/abstract/document/9682981" target="_blank"><b>Toward improving the distributional robustness of risk-aware controllers in learning-enabled environments</b></a><br>
  Astghik Hakobyan, and Insoon Yang<br>
  <i>IEEE Conference on Decision and Control (CDC)</i>, 2021.
</div></li>

<li class="pub j"><span class="pub-tag" title="Journal">J</span><div class="pub-body">
  <a href="https://www.jmlr.org/papers/v22/20-1235.html" target="_blank"><b>Hamilton-Jacobi deep Q-learning for deterministic continuous-time systems with Lipschitz continuous controls</b></a><br>
  Jeongho Kim, Jaeuk Shin, and Insoon Yang<br>
  <i>Journal of Machine Learning Research (JMLR)</i>, 22(206):1-34, 2021.
</div></li>

<li class="pub j"><span class="pub-tag" title="Journal">J</span><div class="pub-body">
  <a href="https://ieeexplore.ieee.org/document/9222209" target="_blank"><b>Wasserstein distributionally robust stochastic control: A data-driven approach</b></a><br>
  Insoon Yang<br>
  <i>IEEE Transactions on Automatic Control</i>, 66(8):3863-3870, 2021.
</div></li>

<li class="pub j"><span class="pub-tag" title="Journal">J</span><div class="pub-body">
  <a href="https://link.springer.com/article/10.1007/s12541-020-00445-2" target="_blank"><b>Appropriate smart factory for SMEs: Concept, application and perspective</b></a><br>
  Woo-Kyun Jung, Dong-Ryul Kim, Hyunsu Lee, Tae-Hun Lee, Insoon Yang, <a href="http://shrm.snu.ac.kr/index.php?hCode=MEMBERS_02_01" target="_blank">Byeng D. Youn</a>, Daniel Zontar, Matthias Brockmann, <a href="https://www.iop.rwth-aachen.de/go/id/rnzg/lidx/1" target="_blank">Christian Brecher</a>, and <a href="http://fab.snu.ac.kr/members/professor.asp" target="_blank">Sung-Hoon Ahn</a><br>
  <i>International Journal of Precision Engineering and Manufacturing</i>, 22:201-215, 2021.
</div></li>

</ul>
</div>

<div class="pub-year" id="pub-2020">
<h3 class="pub-year-h">2020</h3>
<ul class="pubs">
<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="https://ieeexplore.ieee.org/abstract/document/9304488" target="_blank"><b>Minimax control of ambiguous linear stochastic systems using the Wasserstein metric</b></a><br>
  Kihyun Kim, and Insoon Yang<br>
  <i>IEEE Conference on Decision and Control (CDC)</i>, 2020.
</div></li>

<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="https://ieeexplore.ieee.org/abstract/document/9304325/" target="_blank"><b>A stochastic consensus method for nonconvex optimization on the Stiefel manifold</b></a><br>
  Jeongho Kim, Myeongju Kang, Dohyun Kim, Seung-Yeal Ha, and Insoon Yang<br>
  <i>IEEE Conference on Decision and Control (CDC)</i>, 2020.
</div></li>

<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="https://ieeexplore.ieee.org/document/9308288" target="_blank"><b>A3DQN: Adaptive Anderson acceleration for deep Q-networks</b></a><br>
  Melike Ermis, and Insoon Yang<br>
  <i>IEEE Symposium on Adaptive Dynamic Programming and Reinforcement Learning (ADPRL)</i>, 2020.
</div></li>

<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="https://ieeexplore.ieee.org/abstract/document/9341415" target="_blank"><b>Learning-based distributionally robust motion control with Gaussian processes</b></a><br>
  Astghik Hakobyan, and Insoon Yang<br>
  <i>IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)</i>, 2020.
</div></li>

<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="http://proceedings.mlr.press/v120/kim20b.html" target="_blank"><b>Hamilton-Jacobi-Bellman equations for Q-learning in continuous time</b></a><br>
  Jeongho Kim, and Insoon Yang<br>
  <i>Learning for Dynamics and Control (L4DC)</i>, 2020.
</div></li>

<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="https://ieeexplore.ieee.org/document/9196857" target="_blank"><b>Wasserstein distributionally robust motion planning and control with safety constraints using conditional value-at-risk</b></a><br>
  Astghik Hakobyan, and Insoon Yang<br>
  <i>IEEE International Conference on Robotics and Automation (ICRA)</i>, 2020.
</div></li>

<li class="pub j"><span class="pub-tag" title="Journal">J</span><div class="pub-body">
  <a href="https://link.springer.com/article/10.1007/s10957-020-01747-1" target="_blank"><b>A convex optimization approach to dynamic programming in continuous state and action spaces</b></a><br>
  Insoon Yang<br>
  <i>Journal of Optimization Theory and Applications (JOTA)</i>, 187:133-157, 2020.
</div></li>

<li class="pub j"><span class="pub-tag" title="Journal">J</span><div class="pub-body">
  <a href="https://ieeexplore.ieee.org/document/8970355/" target="_blank"><b>Multi-objective predictive taxi dispatch via network flow optimization</b></a><br>
  Beomjun Kim, Jeongho Kim, Subin Huh, Seungil You, and Insoon Yang<br>
  <i>IEEE Access</i>, 8:21437-21452, 2020.
</div></li>

</ul>
</div>

<div class="pub-year" id="pub-2019">
<h3 class="pub-year-h">2019</h3>
<ul class="pubs">
<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="https://ieeexplore.ieee.org/document/9028854" target="_blank"><b>Stochastic subgradient methods for dynamic programming in continuous state and action spaces</b></a><br>
  Sunho Jang, and Insoon Yang<br>
  <i>IEEE Conference on Decision and Control (CDC)</i>, 2019.
</div></li>

<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="https://ieeexplore.ieee.org/document/9028930" target="_blank"><b>On improving the robustness of reinforcement learning-based controllers using disturbance observer</b></a><br>
  Jeong Woo Kim, <a href="http://hshim.wordpress.com" target="_blank">Hyungbo Shim</a>, and Insoon Yang<br>
  <i>IEEE Conference on Decision and Control (CDC)</i>, 2019.
</div></li>

<li class="pub j"><span class="pub-tag" title="Journal">J</span><div class="pub-body">
  <a href="https://ieeexplore.ieee.org/document/8767973" target="_blank"><b>Risk-aware motion planning and control using CVaR-constrained optimization</b></a><br>
  Astghik Hakobyan, Gyeong Chan Kim, and Insoon Yang<br>
  <i>IEEE Robotics and Automation Letters</i>, 4(4):3924-3931, 2019. (Selected for presentation at IROS 19)
</div></li>

<li class="pub j"><span class="pub-tag" title="Journal">J</span><div class="pub-body">
  <a href="https://ieeexplore.ieee.org/document/8848388" target="_blank"><b>Sample efficient home power anomaly detection in real time using semi-supervised learning</b></a><br>
  Xinlin Wang, Insoon Yang, and <a href="http://fab.snu.ac.kr/members/professor.asp" target="_blank">Sung-Hoon Ahn</a><br>
  <i>IEEE Access</i>, 7:139712-139725, 2019.
</div></li>

<li class="pub j"><span class="pub-tag" title="Journal">J</span><div class="pub-body">
  <a href="https://ieeexplore.ieee.org/document/8540897" target="_blank"><b>Submodularity of storage placement optimization in power networks</b></a><br>
  <a href="https://www.ocf.berkeley.edu/~jqin/" target="_blank">Junjie Qin</a>, Insoon Yang, and <a href="https://web.stanford.edu/~ramr/" target="_blank">Ram Rajagopal</a><br>
  <i>IEEE Transactions on Automatic Control</i>, 64(8):3268-3283, 2019. <strong>(Conference version selected as Best Student Paper Award finalist at CDC 16)</strong>
</div></li>

</ul>
</div>

<div class="pub-year" id="pub-2018">
<h3 class="pub-year-h">2018</h3>
<ul class="pubs">
<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="https://ieeexplore.ieee.org/document/8430957/" target="_blank"><b>Safety-aware optimal control of stochastic systems using conditional value-at-risk</b></a><br>
  Samantha Samuelson, and Insoon Yang<br>
  <i>American Control Conference (ACC)</i>, 2018. (<a href="https://arxiv.org/abs/1802.07903" target="_blank">Extended version</a>)
</div></li>

<li class="pub j"><span class="pub-tag" title="Journal">J</span><div class="pub-body">
  <a href="https://www.sciencedirect.com/science/article/pii/S0005109818302073" target="_blank"><b>A dynamic game approach to distributionally robust safety specifications for stochastic systems</b></a><br>
  Insoon Yang<br>
  <i>Automatica</i>, 94:94-101, 2018.
</div></li>

<li class="pub j"><span class="pub-tag" title="Journal">J</span><div class="pub-body">
  <a href="https://link.springer.com/article/10.1007/s40684-018-0057-y" target="_blank"><b>Smart machining process using machine learning: A review and perspective on machining industry</b></a><br>
  Dong-Hyeon Kim, Thomas J. Y. Kim, Xinlin Wang, Mincheol Kim, Ying-Jun Quan, Jin Woo Oh, Soo-Hong Min, Hyungjung Kim, Binayak Bhandari, Insoon Yang, and <a href="http://fab.snu.ac.kr/members/professor.asp" target="_blank">Sung-Hoon Ahn</a><br>
  <i>International Journal of Precision Engineering and Manufacturing-Green Technology</i>, 5(4):555-568, 2018. <strong>(IJPEM-GT Most Cited Article Award, 2020)</strong>
</div></li>

</ul>
</div>

<div class="pub-year" id="pub-2017">
<h3 class="pub-year-h">2017</h3>
<ul class="pubs">
<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="http://ieeexplore.ieee.org/document/8264292/" target="_blank"><b>Distributionally robust stochastic control with conic confidence sets</b></a><br>
  Insoon Yang<br>
  <i>IEEE Conference on Decision and Control (CDC)</i>, 2017.
</div></li>

<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="http://ieeexplore.ieee.org/abstract/document/8062463/" target="_blank"><b>Data-driven distributionally robust control of energy storage to manage wind power fluctuations</b></a><br>
  Samantha Samuelson, and Insoon Yang<br>
  <i>IEEE Conference on Control Technology and Applications (CCTA)</i>, 2017.
</div></li>

<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="https://www.sciencedirect.com/science/article/pii/S240589631732058X" target="_blank"><b>Online combinatorial optimization for interconnected refrigeration systems: Linear approximation and submodularity</b></a><br>
  Insoon Yang<br>
  <i>IFAC World Congress (WC)</i>, 2017.
</div></li>

<li class="pub j"><span class="pub-tag" title="Journal">J</span><div class="pub-body">
  <a href="http://ieeexplore.ieee.org/document/7938642/" target="_blank"><b>A convex optimization approach to distributionally robust Markov decision processes with Wasserstein distance</b></a><br>
  Insoon Yang<br>
  <i>IEEE Control Systems Letters</i>, 1(1):164-169, 2017. (Selected for presentation at CDC 17)
</div></li>

<li class="pub j"><span class="pub-tag" title="Journal">J</span><div class="pub-body">
  <a href="http://epubs.siam.org/doi/abs/10.1137/16M1058492" target="_blank"><b>Optimal control of conditional value-at-risk in continuous time</b></a><br>
  <a href="http://www.christopherwellsmiller.com/" target="_blank">Christopher W. Miller</a>, and Insoon Yang<br>
  <i>SIAM Journal on Control and Optimization</i>, 55(2):856-884, 2017.
</div></li>

<li class="pub j"><span class="pub-tag" title="Journal">J</span><div class="pub-body">
  <a href="http://ieeexplore.ieee.org/abstract/document/7542160/" target="_blank"><b>Variance-constrained risk sharing in stochastic systems</b></a><br>
  Insoon Yang, <a href="https://erg.berkeley.edu/people/callaway-duncan/" target="_blank">Duncan S. Callaway</a>, and <a href="https://people.eecs.berkeley.edu/~tomlin/" target="_blank">Claire J. Tomlin</a><br>
  <i>IEEE Transactions on Automatic Control</i>, 62(4):1865-1879, 2017.
</div></li>

</ul>
</div>

<div class="pub-year" id="pub-2016">
<h3 class="pub-year-h">2016</h3>
<ul class="pubs">
<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="http://ieeexplore.ieee.org/abstract/document/7798348/" target="_blank"><b>Submodularity of energy storage placement in power networks</b></a><br>
  <a href="https://www.ocf.berkeley.edu/~jqin/" target="_blank">Junjie Qin</a>, Insoon Yang, and <a href="https://web.stanford.edu/~ramr/" target="_blank">Ram Rajagopal</a><br>
  <i>IEEE Conference on Decision and Control (CDC)</i>, 2016. <strong>(Best Student Paper Award finalist)</strong>
</div></li>

<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="http://ieeexplore.ieee.org/abstract/document/7525572/" target="_blank"><b>Reducing electricity price volatility via stochastic storage control</b></a><br>
  Insoon Yang, and <a href="https://asu.mit.edu/" target="_blank">Asuman E. Ozdaglar</a><br>
  <i>American Control Conference (ACC)</i>, 2016.
</div></li>

<li class="pub j"><span class="pub-tag" title="Journal">J</span><div class="pub-body">
  <a href="http://ieeexplore.ieee.org/document/7345543/" target="_blank"><b>Approximation algorithms for optimization of combinatorial dynamical systems</b></a><br>
  Insoon Yang, <a href="http://faculty.washington.edu/sburden/" target="_blank">Samuel A. Burden</a>, <a href="https://web.stanford.edu/~ramr/" target="_blank">Ram Rajagopal</a>, <a href="http://robotics.eecs.berkeley.edu/~sastry/" target="_blank">S. Shankar Sastry</a>, and <a href="https://people.eecs.berkeley.edu/~tomlin/" target="_blank">Claire J. Tomlin</a><br>
  <i>IEEE Transactions on Automatic Control</i>, 61(9):2644-2649, 2016.
</div></li>

</ul>
</div>

<div class="pub-year" id="pub-2015-and-earlier">
<h3 class="pub-year-h">2015 and earlier</h3>
<ul class="pubs">
<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="http://ieeexplore.ieee.org/document/7171797/?arnumber=7171797" target="_blank"><b>Indirect load control for financial risk management in electricity markets via risk-limiting dynamic contracts</b></a><br>
  Insoon Yang, <a href="https://erg.berkeley.edu/people/callaway-duncan/" target="_blank">Duncan S. Callaway</a>, and <a href="https://people.eecs.berkeley.edu/~tomlin/" target="_blank">Claire J. Tomlin</a><br>
  <i>American Control Conference (ACC)</i>, 2015.
</div></li>

<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="http://ieeexplore.ieee.org/document/7040149/?arnumber=7040149" target="_blank"><b>Utility learning model predictive control for personal electric loads</b></a><br>
  Insoon Yang, <a href="http://www.idsc.ethz.ch/the-institute/people/person-detail.html?persid=142737" target="_blank">Melanie N. Zeilinger</a>, and <a href="https://people.eecs.berkeley.edu/~tomlin/" target="_blank">Claire J. Tomlin</a><br>
  <i>IEEE Conference on Decision and Control (CDC)</i>, 2014.
</div></li>

<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="http://ieeexplore.ieee.org/document/7028572/" target="_blank"><b>Direct load control for electricity market risk management via risk-limiting dynamic contracts</b></a><br>
  Insoon Yang, <a href="https://erg.berkeley.edu/people/callaway-duncan/" target="_blank">Duncan S. Callaway</a>, and <a href="https://people.eecs.berkeley.edu/~tomlin/" target="_blank">Claire J. Tomlin</a><br>
  <i>Allerton Conference on Communication, Control, and Computing</i>, 2014.
</div></li>

<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="http://www.sciencedirect.com/science/article/pii/S1474667016427138/" target="_blank"><b>Path integral formulation of stochastic optimal control with generalized costs</b></a><br>
  Insoon Yang, <a href="https://igppweb.ucsd.edu/~mmorzfeld/" target="_blank">Matthias Morzfeld</a>, <a href="https://people.eecs.berkeley.edu/~tomlin/" target="_blank">Claire J. Tomlin</a>, and <a href="https://math.berkeley.edu/~chorin/" target="_blank">Alexandre J. Chorin</a><br>
  <i>IFAC World Congress (WC)</i>, 2014.
</div></li>

<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="http://ieeexplore.ieee.org/document/6859294/" target="_blank"><b>Dynamic contracts with partial observations: Application to indirect load control</b></a><br>
  Insoon Yang, <a href="https://erg.berkeley.edu/people/callaway-duncan/" target="_blank">Duncan S. Callaway</a>, and <a href="https://people.eecs.berkeley.edu/~tomlin/" target="_blank">Claire J. Tomlin</a><br>
  <i>American Control Conference (ACC)</i>, 2014.
</div></li>

<li class="pub j"><span class="pub-tag" title="Journal">J</span><div class="pub-body">
  <a href="http://www.sciencedirect.com/science/article/pii/S0167691114002102" target="_blank"><b>Reaction-diffusion systems in protein networks: Global existence and identification</b></a><br>
  Insoon Yang, and <a href="https://people.eecs.berkeley.edu/~tomlin/" target="_blank">Claire J. Tomlin</a><br>
  <i>Systems & Control Letters</i>, 74:50-57, 2014.
</div></li>

<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="http://ieeexplore.ieee.org/document/6760081/" target="_blank"><b>Infinitesimal interconnection variation in nonlinear networked systems</b></a><br>
  Insoon Yang, <a href="http://faculty.washington.edu/sburden/" target="_blank">Samuel A. Burden</a>, <a href="http://robotics.eecs.berkeley.edu/~sastry/" target="_blank">S. Shankar Sastry</a>, and <a href="https://people.eecs.berkeley.edu/~tomlin/" target="_blank">Claire J. Tomlin</a><br>
  <i>IEEE Conference on Decision and Control (CDC)</i>, 2013.
</div></li>

<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="http://ieeexplore.ieee.org/document/6760022/" target="_blank"><b>Regularization-based identification for level set equations</b></a><br>
  Insoon Yang, and <a href="https://people.eecs.berkeley.edu/~tomlin/" target="_blank">Claire J. Tomlin</a><br>
  <i>IEEE Conference on Decision and Control (CDC)</i>, 2013.
</div></li>

<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="http://ieeexplore.ieee.org/document/6580338/" target="_blank"><b>Identification of surface tension in mean curvature flow</b></a><br>
  Insoon Yang, and <a href="https://people.eecs.berkeley.edu/~tomlin/" target="_blank">Claire J. Tomlin</a><br>
  <i>American Control Conference (ACC)</i>, 2013.
</div></li>

<li class="pub c"><span class="pub-tag" title="Conference">C</span><div class="pub-body">
  <a href="http://dl.acm.org/citation.cfm?id=2461359" target="_blank"><b>One-shot computation of reachable sets for differential games</b></a><br>
  Insoon Yang, Sabine Becker-Weimann, <a href="http://www2.lbl.gov/LBL-Programs/lifesciences/BissellLab/main.html" target="_blank">Mina J. Bissell</a>, and <a href="https://people.eecs.berkeley.edu/~tomlin/" target="_blank">Claire J. Tomlin</a><br>
  <i>ACM International Conference on Hybrid Systems: Computation and Control (HSCC)</i>, 2013.
</div></li>

<li class="pub j"><span class="pub-tag" title="Journal">J</span><div class="pub-body">
  <a href="https://link.springer.com/article/10.1007/s12541-009-0020-5" target="_blank"><b>Micro ECM with ultrasonic vibrations using a semi-cylindrical tool</b></a><br>
  Insoon Yang, Min Su Park, and <a href="http://prema.snu.ac.kr/people/people1.php" target="_blank">Chong Nam Chu</a><br>
  <i>International Journal of Precision Engineering and Manufacturing</i>, 10(2):5-10, 2009.
</div></li>

</ul>
</div>
</div>
<script>
(function () {
  var root = document.getElementById('pub-list');
  if (!root) return;
  var btns = Array.prototype.slice.call(document.querySelectorAll('.pub-btn'));
  var count = function (sel) { return root.querySelectorAll(sel).length; };
  var n = { all: count('li.pub'), j: count('li.pub.j'), c: count('li.pub.c') };
  var apply = function (f) {
    root.setAttribute('data-filter', f);
    btns.forEach(function (b) { b.classList.toggle('is-active', b.getAttribute('data-filter') === f); });
    Array.prototype.forEach.call(root.querySelectorAll('.pub-year'), function (y) {
      y.style.display = (f === 'all' || y.querySelector('li.pub.' + f)) ? '' : 'none';
    });
  };
  btns.forEach(function (b) {
    var f = b.getAttribute('data-filter');
    b.textContent = b.textContent.replace(/\s*\(\d+\)\s*$/, '') + ' (' + n[f] + ')';
    b.addEventListener('click', function () { apply(f); });
  });
})();
</script>

<hr>
<dt> <b>Teaching</b><br>
<UL>
<font size=3>
<li> Probability and Random Processes, Sp25, Fa26 (SNU)<br></li>
<li> Stochastic Control and Reinforcement Learning, Sp18, Sp20, Sp21, Sp22, Sp23, Fa25, Fa26 (SNU)<br></li>
<li> Deep Reinforcement Learning, Su19, Su20, Su21, Su22, Su23, Su24, Su25, Su26 (Samsung)<br></li>  
<li> Optimization Theory and Algorithms, Fa19, Fa20, Sp21, Sp22, Fa24, Fa25 (SNU)<br></li>  
<li> Optimization for Machine Learning, Sp26 (SNU)<br></li>  
<li> Linear Algebra for Engineering, Fa17 (USC), Fa24 (SNU)<br></li>
<li> Advanced Control, Fa20, Fa21, Fa22 (SNU)<br></li>
<li> Feedback Control Systems, Fa19 (SNU)<br></li>
<li> Introduction to Robotics and Autonomous Systems, Sp19 (SNU)<br></li>
<li> Optimal Control Theory, Fa18 (SNU)<br></li>
<li> Linear System Theory (EE585), Fa16 (USC)<br></li></font>
</UL>
<hr>
<dt> <b>Ph.D. Students and Postdocs</b><br><br>
<font size=3>  
<dt> <b>Current</b><br>  
<UL>
<font size=3>  
<li> Giho Kim</li>
<li> Chanwoong Park</li>
<li> Jaesuk Joo</li>
<li> Joon Ho Han</li>
<li> Howon Lee</li>
<li> Jungjin Lee</li>
<li> Sukchul Jeong</li>
<li> Sungkwon On</li>
<li> Sejin Kim</li>  
<li> Donghoon Ryu</li>
<li> Gun Choi</li>
</font>  
</UL>
<font size=3>  
<dt> <b>Former</b><br>  
<UL>
<font size=3>  
<li> Astghik Hakobyan (PhD 2023). Current: Assistant Professor, National Polytechnic University of Armenia</li>
<li> Jaeuk Shin (PhD 2026). Current: Naver Labs</li>
<li> Jeongho Kim (Postdoc 2019-21). Current: Assistant Professor of Applied Mathematics, Kyung Hee University</li>
<li> Yeoneung Kim (Postdoc 2021-22). Current: Assistant Professor of Industrial Engineering, Yonsei University</li>
<li> Youngchae Cho (Postdoc 2021-24). Current: Research Associate, Tokyo Institute of Technology</li>
</font>  
</UL>


