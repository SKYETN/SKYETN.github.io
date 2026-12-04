---
layout: lesson
title: "Neuroscience So Far"
---

<style>
.lesson .zh{color:#555}
.muted{color:#888;font-size:12px}
.arch details{margin:0 0 6px}
.arch summary{cursor:pointer;list-style:none;padding:7px 10px;border-radius:8px;background:#f2f3f5;font-weight:600}
.arch summary::-webkit-details-marker{display:none}
.arch summary::before{content:"▸ ";color:#1772d0}
.arch details[open]>summary::before{content:"▾ "}
.arch summary .s,.pill .s{font-weight:400;color:#888;font-size:12px;margin-left:8px}
.arch .kids{margin:6px 0 4px 22px}
.arch .kids summary{background:none;border:1px solid #e5e5e5;font-weight:500;padding:5px 10px}
.arch .nodes{margin:10px 0 14px 12px}
.pill{display:inline-flex;gap:4px;align-items:center;padding:4px 12px;border-radius:999px;background:#f2f3f5;margin:6px 0 10px;font-size:14px}
.pair{display:flex;flex-wrap:wrap;gap:10px;align-items:stretch;margin-bottom:8px}
.camp{flex:1 1 300px;border-radius:14px;padding:12px 14px}
.camp.l{background:rgba(23,114,208,.08)}.camp.r{background:rgba(232,131,58,.09)}
.camp .t{font-size:14px;font-weight:600}
.camp .zh{font-size:12px;margin-bottom:6px}
.badge{display:inline-block;font-size:11px;border:1px solid #ddd;border-radius:999px;padding:0 8px;color:#888;margin:0 6px 8px 0}
.camp table{border-collapse:collapse;width:100%;font-size:12.5px}
.camp td{padding:3px 8px 3px 0;vertical-align:top}
.camp td.n{white-space:nowrap}
.camp td.p a{color:#333;text-decoration:underline;text-underline-offset:2px}
.camp td.d{white-space:nowrap;color:#888;text-align:right}
p.neu{font-size:12px;color:#888;margin:0 0 12px}
</style>

<p class="date">2026-12-04</p>

<p>I can tell the story of computer science from start to end. I cannot do that yet for neuroscience. This post is a map of where I am.<br><span class="zh">计算机的脉络我能讲清楚，神经科学的脉络我还讲不清楚。这一篇是我现在走到哪里的地图。</span></p>

<p>Why I care: AI borrows names from the brain, such as "sleep consolidates memory". It rarely copies the fine biochemistry under the name. I think the molecular switches of memory are where the real break will come from.<br><span class="zh">为什么在意：计算机从大脑借了很多名字，比如「睡眠巩固记忆」，但很少抄到名字下面那些很细的生化机制。我觉得记忆的分子开关才是真正的突破口。</span></p>

<h2>How I built the map</h2>

<p>Top down, the skeleton. I use the nine parts of Kandel's <em>Principles of Neural Science</em> (6th edition): from cells and synapses, to movement, emotion, development, memory, and disease. I check it against the 11 themes of the Society for Neuroscience 2026 meeting. Those are the labels researchers pick for their own work.<br><span class="zh">从上往下定骨架：用 Kandel《Principles of Neural Science》第 6 版的 9 个部分，从细胞和突触，到运动、情绪、发育、记忆和疾病；再用美国神经科学学会 2026 年会的 11 个主题对照，那是研究者给自己的工作选的分类。</span></p>

<p>Bottom up, the nodes. I collect viewpoints from about 420 people in neuroscience departments and programs. 463 of them are about the nervous system itself. A node is a place where two real people say different things about the same question.<br><span class="zh">从下往上长节点：我收了神经科学系和项目里大约 420 位老师的观点，其中 463 条讲的是神经系统本身。一个节点，就是两个真实的人在同一件事上说法不同的地方。</span></p>

<p>My first try went top down for the nodes too: 24 classic textbook debates, such as PKMζ, CaMKII, and reconsolidation. Only 18 of 463 viewpoints (3%) landed on them. The people I follow argue about other things now. So I threw it away and let the nodes grow from what they say.<br><span class="zh">第一次我连节点也从上往下想：24 个教科书里的经典争论，比如 PKMζ、CaMKII、再巩固。463 条观点只挂上 18 条（3%）。我关注的这些人现在吵的是别的事。所以我把它扔了，让节点从他们说的话里长出来。</span></p>

<h2>The map so far</h2>

<p>11 problems, 22 nodes, 81 viewpoints. Open a part to see the problems, the nodes, and the two sides of each node. People are shown by initials. Each line links to the paper.<br><span class="zh">11 道题、22 个节点、81 条观点。点开一个部分，可以看到题、节点和每个节点的两边。人名只写缩写，每一行都链到原文。</span></p>

<div class="arch">
<details><summary>II–III · Cells and synapses<span class="s">细胞和突触 · 1 problem · 8 viewpoints</span></summary><div class="kids">
<details><summary>Molecular basis of synaptic plasticity<span class="s">突触可塑性的分子 · 3 nodes · 8 viewpoints</span></summary><div class="nodes">
<div class="pill"><b>Entry point of plasticity</b><span class="s">可塑性的入口</span></div><div class="pair">
<div class="camp l"><div class="t">NMDA receptor as the core</div><div class="zh">NMDA 受体为中心</div><span class="badge g">1 viewpoint</span><table><tr><td class="n">R. M.</td><td class="p"><a href="https://doi.org/10.1038/s41593-026-02469-9">SIK3 controls NMDA receptor synaptic localization by phosphorylating GluN1.</a></td><td class="d">2026-10-21</td></tr></table></div>
<div class="camp r"><div class="t">Several NMDA-independent pathways</div><div class="zh">不依赖 NMDA 的多条通路</div><span class="badge g">1 viewpoint</span><table><tr><td class="n">R. H.</td><td class="p"><a href="https://doi.org/10.1523/jneurosci.1386-26.2026">Visual cortex has NMDA receptor-independent LTD, triggered by combined GPCR activation.</a></td><td class="d">2026-11-03</td></tr></table></div>
</div>
<div class="pill"><b>Molecular maintenance of memory</b><span class="s">记忆的分子维持</span></div><div class="pair">
<div class="camp l"><div class="t">Locally at the synapse</div><div class="zh">在突触局部</div><span class="badge g">3 viewpoints</span><table><tr><td class="n">R. H.</td><td class="p"><a href="https://doi.org/10.1073/pnas.2602111123">Synaptic protein turnover depends on sex and experience. This supports long-term memory stability.</a></td><td class="d">2026-07-07</td></tr><tr><td class="n">J. B.</td><td class="p"><a href="https://doi.org/10.1016/j.isci.2026.116188">Translin/Trax RNase activity is vital for miRNA, synaptic plasticity and memory.</a></td><td class="d">2026-06-04</td></tr><tr><td class="n">K. D.</td><td class="p"><a href="https://doi.org/10.1126/sciadv.aee0620">Distal neurons contain ribosome-carrying vesicles that boost activity-dependent local translation.</a></td><td class="d">2026-11-18</td></tr></table></div>
<div class="camp r"><div class="t">In the nucleus</div><div class="zh">在细胞核里</div><span class="badge g">1 viewpoint</span><table><tr><td class="n">M. L.</td><td class="p"><a href="https://doi.org/10.25740/xy716hq2485">Chromatin states regulate neuronal states and affect memory formation.</a></td><td class="d">2026-09-02</td></tr></table></div>
</div>
<div class="pill"><b>Role of dendrites</b><span class="s">树突的作用</span></div><div class="pair">
<div class="camp l"><div class="t">Dendrites do local learning themselves</div><div class="zh">树突自己做局部学习</div><span class="badge g">1 viewpoint</span><table><tr><td class="n">K. B.</td><td class="p"><a href="https://doi.org/10.5281/zenodo.22640203">Dendrites learn to detect input sequences via local plasticity</a></td><td class="d">2026-09-07</td></tr></table></div>
<div class="camp r"><div class="t">Traditional integration models must change</div><div class="zh">传统整合模型要改</div><span class="badge g">1 viewpoint</span><table><tr><td class="n">M. L.</td><td class="p"><a href="https://doi.org/10.1126/sciadv.adz4123">Isolated synaptic potentials attenuate highly in live dendrites, challenging traditional integration models</a></td><td class="d">2026-08-14</td></tr></table></div>
</div>
</div></details>
</div></details>
<details><summary>II · Cells<span class="s">细胞 · 1 problem · 4 viewpoints</span></summary><div class="kids">
<details><summary>Glial cells<span class="s">胶质细胞 · 1 node · 4 viewpoints</span></summary><div class="nodes">
<div class="pill"><b>How much glia matter in disease</b><span class="s">胶质在病里的分量</span></div><div class="pair">
<div class="camp l"><div class="t">Glia are the main cause</div><div class="zh">胶质是主因</div><span class="badge g">3 viewpoints</span><table><tr><td class="n">T. N.</td><td class="p"><a href="https://doi.org/10.1126/sciadv.aeg8139">Hearing loss in spen mutant zebrafish comes from abnormal astrocytes. Silencing them restores function.</a></td><td class="d">2026-11-11</td></tr><tr><td class="n">A. K.</td><td class="p"><a href="https://doi.org/10.1002/alz.71666">Astrocyte GCPII activation impairs glymphatic function in aging brain causing postoperative cognitive impairment</a></td><td class="d">2026-07-01</td></tr><tr><td class="n">D. B.</td><td class="p"><a href="https://doi.org/10.1126/sciadv.aef6777">Emotional behavioral problems in epilepsy arise from astrocyte redox imbalance, not seizures</a></td><td class="d">2026-07-29</td></tr></table></div>
<div class="camp r"><div class="t">Limited impact</div><div class="zh">影响有限</div><span class="badge g">1 viewpoint</span><table><tr><td class="n">M. W.</td><td class="p"><a href="https://doi.org/10.7554/elife.87589">Astrocyte neuroligin deletion does not affect mature synapse number</a></td><td class="d">2026-08-04</td></tr></table></div>
</div>
</div></details>
</div></details>
<details><summary>V · Movement<span class="s">运动 · 1 problem · 4 viewpoints</span></summary><div class="kids">
<details><summary>Movement and habits<span class="s">运动和习惯 · 2 nodes · 4 viewpoints</span></summary><div class="nodes">
<div class="pill"><b>Habit formation</b><span class="s">习惯的形成</span></div><div class="pair">
<div class="camp l"><div class="t">Gradual accumulation</div><div class="zh">渐进积累</div><span class="badge g">1 viewpoint</span><table><tr><td class="n">A. B.</td><td class="p"><a href="https://doi.org/10.7554/elife.101671">People can turn a new gait into an automatic action within minutes.</a></td><td class="d">2026-02-03</td></tr></table></div>
<div class="camp r"><div class="t">Sudden shift</div><div class="zh">突然转变</div><span class="badge g">1 viewpoint</span><table><tr><td class="n">A. C.</td><td class="p"><a href="https://doi.org/10.1038/s41467-026-71048-0">Mouse habit formation is not gradual but sudden after stable discrimination.</a></td><td class="d">2026-03-31</td></tr></table></div>
</div>
<div class="pill"><b>What motor cortex encodes</b><span class="s">运动皮层编码的内容</span></div><div class="pair">
<div class="camp l"><div class="t">Action intention</div><div class="zh">动作意图</div><span class="badge g">1 viewpoint</span><table><tr><td class="n">R. A. A.</td><td class="p"><a href="https://doi.org/10.1016/j.cell.2026.07.032">Motor cortex mainly encodes action intention. Parietal lobe in</a></td><td class="d">2026-08-11</td></tr></table></div>
<div class="camp r"><div class="t">Changes with motivational state</div><div class="zh">随动机状态改变</div><span class="badge g">1 viewpoint</span><table><tr><td class="n">K. D.</td><td class="p"><a href="https://doi.org/10.64898/2026.11.05.764652">Cortex-medulla communication depends on motivation state. Different motivations encode different actions.</a></td><td class="d">2026-11-06</td></tr></table></div>
</div>
</div></details>
</div></details>
<details><summary>VI · Emotion, motivation, homeostasis<span class="s">情绪、动机和稳态 · 2 problems · 5 viewpoints</span></summary><div class="kids">
<details><summary>Sleep<span class="s">睡眠 · 1 node · 2 viewpoints</span></summary><div class="nodes">
<div class="pill"><b>Sleep and memory decline</b><span class="s">睡眠和记忆衰退</span></div><div class="pair">
<div class="camp l"><div class="t">Improve sleep to save memory</div><div class="zh">改善睡眠能救记忆</div><span class="badge g">1 viewpoint</span><table><tr><td class="n">A. G. P.</td><td class="p"><a href="https://doi.org/10.1007/s44470-026-00087-7">Cognitive behavioral therapy for insomnia may improve memory in older adults by boosting slow waves.</a></td><td class="d">2026-06-16</td></tr></table></div>
<div class="camp r"><div class="t">Limited effect after cognitive decline</div><div class="zh">认知下降以后效果有限</div><span class="badge g">1 viewpoint</span><table><tr><td class="n">A. G. P.</td><td class="p"><a href="https://doi.org/10.1002/alz.71371">Non-drug insomnia treatment in MCI elders works less well long-term than in cognitively normal people.</a></td><td class="d">2026-06-01</td></tr></table></div>
</div>
</div></details>
<details><summary>Reward and motivation<span class="s">奖赏和动机 · 1 node · 3 viewpoints</span></summary><div class="nodes">
<div class="pill"><b>How dopamine acts</b><span class="s">多巴胺的作用方式</span></div><div class="pair">
<div class="camp l"><div class="t">Dopamine drives it alone</div><div class="zh">多巴胺单独驱动</div><span class="badge g">1 viewpoint</span><table><tr><td class="n">P. J.</td><td class="p"><a href="https://doi.org/10.1038/s41386-026-02420-3">Sequence termination cues drive automatic habitual strategies via dopamine mechanisms</a></td><td class="d">2026-05-02</td></tr></table></div>
<div class="camp r"><div class="t">Together with other transmitters</div><div class="zh">和其他递质一起</div><span class="badge g">2 viewpoints</span><table><tr><td class="n">N. E.</td><td class="p"><a href="https://doi.org/10.1038/s41467-026-70519-8">Dopamine and serotonin oppositely regulate D2 medium spiny neurons and jointly control cocaine reward.</a></td><td class="d">2026-03-14</td></tr><tr><td class="n">J. K.</td><td class="p"><a href="https://doi.org/10.1523/jneurosci.0444-26.2026">Cholecystokinin released from dopamine neuron somatodendrites broadly strengthens ventral tegmental area synapses.</a></td><td class="d">2026-09-16</td></tr></table></div>
</div>
</div></details>
</div></details>
<details><summary>VII · Development<span class="s">发育 · 1 problem · 14 viewpoints</span></summary><div class="kids">
<details><summary>Neurodevelopment and critical periods<span class="s">神经发育和关键期 · 4 nodes · 14 viewpoints</span></summary><div class="nodes">
<div class="pill"><b>Maps in sensory cortex</b><span class="s">感觉皮层的地图</span></div><div class="pair">
<div class="camp l"><div class="t">Present before experience</div><div class="zh">经验之前就有</div><span class="badge g">2 viewpoints</span><table><tr><td class="n">P. K.</td><td class="p"><a href="https://doi.org/10.1038/s41467-026-77454-8">Mouse subplate neurons form precise maps before sensory experience begins</a></td><td class="d">2026-09-09</td></tr><tr><td class="n">P. K.</td><td class="p"><a href="https://doi.org/10.1126/sciadv.aea2814">Before ear opening, young mice self-vocalization activates auditory cortex via internal pathways, stronger than external sound.</a></td><td class="d">2026-07-03</td></tr></table></div>
<div class="camp r"><div class="t">Shaped by experience</div><div class="zh">经验塑造</div><span class="badge g">2 viewpoints</span><table><tr><td class="n">D. B.</td><td class="p"><a href="https://doi.org/10.1002/glia.70141">Developing sensory neurons and astrocytes show conserved correlated activity across sensory pathways.</a></td><td class="d">2026-05-01</td></tr><tr><td class="n">P. K.</td><td class="p"><a href="https://doi.org/10.1523/eneuro.0205-26.2026">Brief visual deprivation enhances auditory processing by remodeling layer 6 input in auditory cortex.</a></td><td class="d">2026-10-09</td></tr></table></div>
</div>
<div class="pill"><b>Circuit assembly</b><span class="s">回路的组装</span></div><div class="pair">
<div class="camp l"><div class="t">Precise molecular matching</div><div class="zh">分子配对精确指定</div><span class="badge g">3 viewpoints</span><table><tr><td class="n">L. H. W.</td><td class="p"><a href="https://doi.org/10.1016/j.celrep.2026.117827">Pleiotrophin binds heparan sulfate-modified neurexin1 to control presynaptic assembly and function.</a></td><td class="d">2026-08-12</td></tr><tr><td class="n">S. Q.</td><td class="p"><a href="https://doi.org/10.1016/j.cub.2026.07.001">Heterophilic Ten-m and Caps binding drives dendrite separation in the Drosophila olfactory circuit.</a></td><td class="d">2026-09-21</td></tr><tr><td class="n">L. L.</td><td class="p"><a href="https://doi.org/10.7554/elife.109394">Different Rab proteins control distinct steps of neural circuit assembly.</a></td><td class="d">2026-10-13</td></tr></table></div>
<div class="camp r"><div class="t">Grow randomly first, then stabilize</div><div class="zh">先随机生长再稳定</div><span class="badge g">1 viewpoint</span><table><tr><td class="n">K. S.</td><td class="p"><a href="https://doi.org/10.1038/s41593-026-02278-0">Dendrite morphology shaped by random growth and ligand-receptor interaction stabilization</a></td><td class="d">2026-05-04</td></tr></table></div>
</div>
<div class="pill"><b>Reopen plasticity window in adulthood</b><span class="s">成年后重开可塑性窗口</span></div><div class="pair">
<div class="camp l"><div class="t">Can reopen</div><div class="zh">能重开</div><span class="badge g">2 viewpoints</span><table><tr><td class="n">R. H.</td><td class="p"><a href="https://doi.org/10.1016/j.neuron.2026.10.013">Antisense oligonucleotide silencing rescues neural development defects in AMPA receptor gain-of-function mice.</a></td><td class="d">2026-11-11</td></tr><tr><td class="n">G. D.</td><td class="p"><a href="https://doi.org/10.1146/annurev-neuro-112723-045129">Hallucinogens treat psychiatric disease by remodeling extracellular matrix to reopen critical periods.</a></td><td class="d">2026-04-16</td></tr></table></div>
<div class="camp r"><div class="t">Hard to reopen</div><div class="zh">难重开</div><span class="badge g">2 viewpoints</span><table><tr><td class="n">A. K.</td><td class="p"><a href="https://doi.org/10.1016/j.expneurol.2026.115999">Therapeutic hypothermia does not prevent hippocampal interneuron maturation failure after hypoxia-ischemia</a></td><td class="d">2026-09-01</td></tr><tr><td class="n">R. M.</td><td class="p"><a href="https://doi.org/10.1038/s41593-026-02500-z">Multi-lab tests find psilocybin&#x27;s behavioral effects in mice hard to reproduce reliably.</a></td><td class="d">2026-11-02</td></tr></table></div>
</div>
<div class="pill"><b>How well organoids represent the human brain</b><span class="s">类器官代表人脑的程度</span></div><div class="pair">
<div class="camp l"><div class="t">Yes, they can</div><div class="zh">能代表</div><span class="badge g">1 viewpoint</span><table><tr><td class="n">S. P. P.</td><td class="p"><a href="https://doi.org/10.1016/j.neuron.2026.09.004">Stem cell models like organoids make human neuroscience more accessible</a></td><td class="d">2026-11-01</td></tr></table></div>
<div class="camp r"><div class="t">Only in part</div><div class="zh">代表有限</div><span class="badge g">1 viewpoint</span><table><tr><td class="n">J. K.</td><td class="p"><a href="https://doi.org/10.1038/s41586-026-11032-2">Human brain organoids in mice allow study of human neural development. Space limits and host competition block integration.</a></td><td class="d">2026-09-16</td></tr></table></div>
</div>
</div></details>
</div></details>
<details open><summary>VIII · Learning and memory<span class="s">学习和记忆 · 1 problem · 17 viewpoints</span></summary><div class="kids">
<details><summary>Hippocampus and memory<span class="s">海马和记忆 · 4 nodes · 17 viewpoints</span></summary><div class="nodes">
<div class="pill"><b>What hippocampus encodes</b><span class="s">海马编码的内容</span></div><div class="pair">
<div class="camp l"><div class="t">Space itself</div><div class="zh">空间本身</div><span class="badge g">2 viewpoints</span><table><tr><td class="n">J. K.</td><td class="p"><a href="https://doi.org/10.1016/j.cub.2026.02.031">Head direction cells and place cells rapidly calibrate path integration gain together.</a></td><td class="d">2026-03-17</td></tr><tr><td class="n">L. G.</td><td class="p"><a href="https://doi.org/10.1016/j.cub.2026.07.042">Topological input from hippocampal CA1 to subiculum determines subiculum spatial coding</a></td><td class="d">2026-08-12</td></tr></table></div>
<div class="camp r"><div class="t">Varies with task and behavior</div><div class="zh">随任务和行为变</div><span class="badge g">4 viewpoints</span><table><tr><td class="n">L. G.</td><td class="p"><a href="https://doi.org/10.1038/s41467-026-76686-y">Behavioral preferences in successor representation models unify subiculum spatial responses.</a></td><td class="d">2026-08-31</td></tr><tr><td class="n">M. A. W.</td><td class="p"><a href="https://doi.org/10.1016/j.celrep.2024.115028">Hippocampus gradually forms low-dimensional maps matching environment structure and replays navigation in sleep.</a></td><td class="d">2024-11-28</td></tr><tr><td class="n">M. S.</td><td class="p"><a href="https://doi.org/10.1038/s41467-026-77885-3">Navigation strategy shapes how hippocampus represents space</a></td><td class="d">2026-09-24</td></tr><tr><td class="n">I. S.</td><td class="p"><a href="https://doi.org/10.1177/15357597261436406">Hippocampal long-axis functions differ; animal navigation may not apply to human episodic memory</a></td><td class="d">2026-06-02</td></tr></table></div>
</div>
<div class="pill"><b>Stability of memory representations</b><span class="s">记忆表征的稳定性</span></div><div class="pair">
<div class="camp l"><div class="t">Always changing</div><div class="zh">一直在变</div><span class="badge g">2 viewpoints</span><table><tr><td class="n">M. S.</td><td class="p"><a href="https://doi.org/10.1016/j.celrep.2026.117890">Anterior cingulate cortex encodes stable object location with highly dynamic neurons.</a></td><td class="d">2026-08-27</td></tr><tr><td class="n">U. R.</td><td class="p"><a href="https://doi.org/10.1038/s41562-026-02537-x">Hippocampus uses fast dynamic coding for context, medial frontal slow static coding for generalization.</a></td><td class="d">2026-08-17</td></tr></table></div>
<div class="camp r"><div class="t">Stable anchors exist</div><div class="zh">有稳定锚点</div><span class="badge g">1 viewpoint</span><table><tr><td class="n">Neuroscience News</td><td class="p"><a href="https://neurosciencenews.com/head-direction-memory-stability-30349/">The brain&#x27;s entorhinal direction system stays stable for months. It anchors memory while the hippocampus reorganizes.</a></td><td class="d">2026-03-20</td></tr></table></div>
</div>
<div class="pill"><b>Rhythms and information transfer between brain regions</b><span class="s">节律和脑区间的信息传递</span></div><div class="pair">
<div class="camp l"><div class="t">Rhythms route information</div><div class="zh">节律在路由信息</div><span class="badge g">4 viewpoints</span><table><tr><td class="n">E. K. M.</td><td class="p"><a href="https://doi.org/10.1016/j.celrep.2026.118262">Frontal theta rhythm flexibly coordinates regional firing. Information flow direction changes with choice and outcome.</a></td><td class="d">2026-11-05</td></tr><tr><td class="n">M. S.</td><td class="p"><a href="https://doi.org/10.1016/j.neuron.2026.05.002">Prefrontal gamma oscillations support flexible behavior by adjusting connections among cell types.</a></td><td class="d">2026-06-08</td></tr><tr><td class="n">T. C.</td><td class="p"><a href="https://doi.org/10.1073/pnas.2619920123">Olfactory cortex activity is organized by breathing phase, not absolute time.</a></td><td class="d">2026-11-06</td></tr><tr><td class="n">U. R.</td><td class="p"><a href="https://doi.org/10.1038/s41593-026-02403-z">Hippocampal-amygdala ripple synchronization promotes cross-regional neuronal co-firing for working memory.</a></td><td class="d">2026-08-12</td></tr></table></div>
<div class="camp r"><div class="t">Information spreads across the whole brain</div><div class="zh">信息散在全脑</div><span class="badge g">1 viewpoint</span><table><tr><td class="n">I. F.</td><td class="p"><a href="https://doi.org/10.1038/s41586-025-09235-0">Whole-brain recording shows visual, choice, action and reward signals spread across many regions, not a few.</a></td><td class="d">2025-09-03</td></tr></table></div>
</div>
<div class="pill"><b>What decides what we remember</b><span class="s">决定记住的因素</span></div><div class="pair">
<div class="camp l"><div class="t">Firing at the moment of encoding</div><div class="zh">编码那一刻的放电</div><span class="badge g">1 viewpoint</span><table><tr><td class="n">U. R.</td><td class="p"><a href="https://doi.org/10.1038/s41593-026-02493-9">Amygdala neurons that prefer a stimulus fire stronger and predict later memory.</a></td><td class="d">2026-10-27</td></tr></table></div>
<div class="camp r"><div class="t">Reward and prediction error</div><div class="zh">奖赏和预测误差</div><span class="badge g">2 viewpoints</span><table><tr><td class="n">A. W.</td><td class="p"><a href="https://doi.org/10.1016/j.neuropsychologia.2026.109611">Ventral striatum tracks intrinsic reward from successful retrieval. Caudate handles effortful cognitive control.</a></td><td class="d">2026-10-14</td></tr><tr><td class="n">A. W.</td><td class="p"><a href="https://doi.org/10.7554/elife.109678">Stronger memory prediction error boosts cognitive control, attention, and arousal.</a></td><td class="d">2026-10-21</td></tr></table></div>
</div>
</div></details>
</div></details>
<details><summary>VIII · Cognition<span class="s">认知 · 1 problem · 3 viewpoints</span></summary><div class="kids">
<details><summary>Localization of brain function<span class="s">脑功能的定位 · 1 node · 3 viewpoints</span></summary><div class="nodes">
<div class="pill"><b>Localization of function</b><span class="s">功能的定位</span></div><div class="pair">
<div class="camp l"><div class="t">Dedicated brain regions</div><div class="zh">专门脑区</div><span class="badge g">2 viewpoints</span><table><tr><td class="n">J. B. T.</td><td class="p"><a href="https://doi.org/10.1073/pnas.2520095123">Language networks stay inactive during logical reasoning. Thought language is not natural language.</a></td><td class="d">2026-07-06</td></tr><tr><td class="n">E. F.</td><td class="p"><a href="https://doi.org/10.1038/s41467-026-75745-8">No language task is needed. Data from any task can find language networks in single brains.</a></td><td class="d">2026-08-13</td></tr></table></div>
<div class="camp r"><div class="t">Distributed across the whole brain</div><div class="zh">分布在全脑</div><span class="badge g">1 viewpoint</span><table><tr><td class="n">S. B.</td><td class="p"><a href="https://doi.org/10.1523/jneurosci.1083-26.2026">Claustrum coordinates behaviors via parallel networks in health and disease.</a></td><td class="d">2026-11-11</td></tr></table></div>
</div>
</div></details>
</div></details>
<details><summary>IX · Disease<span class="s">疾病 · 3 problems · 26 viewpoints</span></summary><div class="kids">
<details><summary>Neurodegeneration and aging<span class="s">神经退行和衰老 · 3 nodes · 18 viewpoints</span></summary><div class="nodes">
<div class="pill"><b>Where Alzheimer&#x27;s starts</b><span class="s">阿尔茨海默的起点</span></div><div class="pair">
<div class="camp l"><div class="t">Amyloid</div><div class="zh">淀粉样蛋白</div><span class="badge g">2 viewpoints</span><table><tr><td class="n">E. M.</td><td class="p"><a href="https://doi.org/10.1001/jama.2026.13116">Centiloid thresholds for amyloid PET can diagnose Alzheimer&#x27;s disease</a></td><td class="d">2026-10-01</td></tr><tr><td class="n">V. D.</td><td class="p"><a href="https://doi.org/10.1073/pnas.2525028123">PARP1 inhibition reduces amyloid pathology and cognitive decline in Alzheimer&#x27;s models</a></td><td class="d">2026-05-15</td></tr></table></div>
<div class="camp r"><div class="t">tau and synapses</div><div class="zh">tau 和突触</div><span class="badge g">3 viewpoints</span><table><tr><td class="n">C. S.</td><td class="p"><a href="https://doi.org/10.1073/pnas.2519253122">C4d binds LilrB2 with high affinity. It rises in Alzheimer&#x27;s disease and drives synapse pruning.</a></td><td class="d">2025-09-18</td></tr><tr><td class="n">T. S.</td><td class="p"><a href="https://doi.org/10.1002/ana.78331">Molecular mechanisms of synaptic loss in Alzheimer&#x27;s disease remain unclear. Research faces challenges.</a></td><td class="d">2026-08-20</td></tr><tr><td class="n">K. A.</td><td class="p"><a href="https://doi.org/10.1212/wnl.0000000000218686">Plasma p-tau217 predicts cognitive and functional decline in Lewy body disease.</a></td><td class="d">2026-11-11</td></tr></table></div>
<div class="camp l"><div class="t">Vasculature and white matter</div><div class="zh">血管和白质</div><span class="badge g">3 viewpoints</span><table><tr><td class="n">I. L. L.</td><td class="p"><a href="https://doi.org/10.1007/s11357-025-01805-4">White matter lesions link to dementia without effective treatment; basic and clinical research needed.</a></td><td class="d">2025-07-21</td></tr><tr><td class="n">W. D.</td><td class="p"><a href="https://doi.org/10.1002/trc2.70308">Amyloid and CADASIL mice show different brain microbleed distributions</a></td><td class="d">2026-07-01</td></tr><tr><td class="n">M. A.</td><td class="p"><a href="https://doi.org/10.1002/alz.71828">Oxygen extraction fraction may be a physiological marker of vascular cognitive impairment in small vessel disease</a></td><td class="d">2026-09-01</td></tr></table></div>
<div class="camp r"><div class="t">Whole-body metabolism and immunity</div><div class="zh">全身代谢和免疫</div><span class="badge g">1 viewpoint</span><table><tr><td class="n">S. M.</td><td class="p"><a href="https://doi.org/10.1016/j.celrep.2026.117499">Alzheimer&#x27;s mice show multi-organ metabolic disruption, involving carnitine, bile acids, and neurotransmitters.</a></td><td class="d">2026-06-17</td></tr></table></div>
</div>
<p class="neu">Neutral 中立: K. M. P.</p>
<div class="pill"><b>Sources of brain aging</b><span class="s">大脑衰老的来源</span></div><div class="pair">
<div class="camp l"><div class="t">From inside the brain</div><div class="zh">脑内</div><span class="badge g">2 viewpoints</span><table><tr><td class="n">T. W. C.</td><td class="p"><a href="https://doi.org/10.1016/j.celrep.2026.117919">Microglia show core activation programs in aging, brain-region specific, partly reversed by parabiosis.</a></td><td class="d">2026-08-28</td></tr><tr><td class="n">A. B.</td><td class="p"><a href="https://doi.org/10.1126/sciadv.aeh9771">Aged neural stem cell membrane lipids change with age. More polyunsaturated fatty acids affect aging.</a></td><td class="d">2026-07-29</td></tr></table></div>
<div class="camp r"><div class="t">From the whole body</div><div class="zh">全身</div><span class="badge g">4 viewpoints</span><table><tr><td class="n">K. A.</td><td class="p"><a href="https://doi.org/10.1126/science.aea3075">Tissue macrophages clear aged neutrophils less well, causing organ aging. Blocking EP2 signaling reverses this.</a></td><td class="d">2026-07-16</td></tr><tr><td class="n">M. A.</td><td class="p"><a href="https://doi.org/10.1016/j.neurobiolaging.2026.09.009">In older adults, blood inflammation markers link to white matter microstructure.</a></td><td class="d">2026-09-21</td></tr><tr><td class="n">T. W. C.</td><td class="p"><a href="https://doi.org/10.1038/s41591-026-04648-4">Menopause accelerates brain aging via blood protein changes and raises dementia risk.</a></td><td class="d">2026-09-22</td></tr><tr><td class="n">A. B.</td><td class="p"><a href="https://doi.org/10.1016/j.celrep.2026.117902">Gut secreted proteins change with aging. Some secretases regulate lifespan.</a></td><td class="d">2026-08-27</td></tr></table></div>
</div>
<div class="pill"><b>What to do with misfolded proteins</b><span class="s">坏蛋白的处理</span></div><div class="pair">
<div class="camp l"><div class="t">Lower the protein</div><div class="zh">降低它</div><span class="badge g">1 viewpoint</span><table><tr><td class="n">T. D.</td><td class="p"><a href="https://doi.org/10.1073/pnas.2526461123">Chimeric molecules targeting α-synuclein mRNA degradation reduce protein levels, offering therapeutic ideas for related neurodegenerative diseases</a></td><td class="d">2026-07-14</td></tr></table></div>
<div class="camp r"><div class="t">The protein has normal jobs</div><div class="zh">它有正常功能</div><span class="badge g">1 viewpoint</span><table><tr><td class="n">J. D.</td><td class="p"><a href="https://doi.org/10.1146/annurev-neuro-112723-051616">α-synuclein acts widely in normal neural function, beyond the presynapse.</a></td><td class="d">2026-07-01</td></tr></table></div>
</div>
</div></details>
<details><summary>Injury and repair<span class="s">损伤和修复 · 1 node · 3 viewpoints</span></summary><div class="nodes">
<div class="pill"><b>Self-repair after injury</b><span class="s">损伤后的自我修复</span></div><div class="pair">
<div class="camp l"><div class="t">Can reorganize to compensate</div><div class="zh">能重组补偿</div><span class="badge g">1 viewpoint</span><table><tr><td class="n">Neuroscience News</td><td class="p"><a href="https://neurosciencenews.com/stroke-brain-age-reorganization-30392/">After severe stroke, intact brain regions reorganize and show younger structural features to compensate.</a></td><td class="d">2026-03-26</td></tr></table></div>
<div class="camp r"><div class="t">Repair can go wrong</div><div class="zh">修复会出错</div><span class="badge g">2 viewpoints</span><table><tr><td class="n">M. B.</td><td class="p"><a href="https://doi.org/10.1161/strokeaha.125.054237">Young mice show delayed neurodegeneration and cognitive decline after stroke</a></td><td class="d">2026-06-01</td></tr><tr><td class="n">M. B.</td><td class="p"><a href="https://doi.org/10.1161/strokeaha.126.055693">After stroke, new hippocampal neurons increase but are misplaced. This holds across models.</a></td><td class="d">2026-07-16</td></tr></table></div>
</div>
</div></details>
<details><summary>Brain mechanisms of depression<span class="s">抑郁的脑机制 · 1 node · 5 viewpoints</span></summary><div class="nodes">
<div class="pill"><b>Where depression sits</b><span class="s">抑郁的落点</span></div><div class="pair">
<div class="camp l"><div class="t">Specific circuits</div><div class="zh">特定回路</div><span class="badge g">2 viewpoints</span><table><tr><td class="n">M. S.</td><td class="p"><a href="https://doi.org/10.1038/s41380-026-03837-4">Stanford neuromodulation therapy rapidly treats depression via neurophysiological changes in specific brain regions</a></td><td class="d">2026-09-02</td></tr><tr><td class="n">C. K.</td><td class="p"><a href="https://doi.org/10.1016/j.biopsych.2026.09.027">TMS response variability in treatment-resistant depression links to excitation-inhibition balance and frontolimbic connectivity.</a></td><td class="d">2026-10-12</td></tr></table></div>
<div class="camp r"><div class="t">Whole brain and whole body</div><div class="zh">全脑和全身</div><span class="badge g">3 viewpoints</span><table><tr><td class="n">I. G.</td><td class="p"><a href="https://doi.org/10.1037/abn0001161">Exercise boosts energy in depression depending on time of day</a></td><td class="d">2026-09-14</td></tr><tr><td class="n">I. G.</td><td class="p"><a href="https://doi.org/10.1016/j.biopsych.2026.10.028">Brain structural aging accelerates with age in unmedicated depression patients</a></td><td class="d">2026-11-03</td></tr><tr><td class="n">C. K.</td><td class="p"><a href="https://doi.org/10.1038/s44220-026-00729-y">Antidepressants and placebo early alter brain functional connectivity, but mechanisms unclear.</a></td><td class="d">2026-09-18</td></tr></table></div>
</div>
</div></details>
</div></details>
</div>

<h2>What is still open</h2>

<p>Many neuroscience viewpoints have no node yet. Most are about the senses, movement, and methods. Some nodes have only one side so far, such as the molecules of sleep pressure. I will add nodes when two real sides show up.<br><span class="zh">还有很多神经科学的观点没有节点，大多是感觉、运动和方法。有些节点目前只有一边，比如睡眠压力的分子。等两边都出现真实的人，再长成节点。</span></p>

<p>Next, I take the memory nodes, such as where memory is kept in the cell and whether a memory code stays stable, and ask what a machine would need to copy them.<br><span class="zh">下一步，拿记忆相关的节点，比如记忆在细胞里存在哪、记忆的编码稳不稳，去问：机器要抄到这一层，需要什么。</span></p>

<p class="muted">Sources: Kandel et al., <em>Principles of Neural Science</em>, 6th ed. (2021); Society for Neuroscience, Neuroscience 2026 Themes and Topics. The map was built with Claude Code and DeepSeek from my Obsidian notes.</p>
