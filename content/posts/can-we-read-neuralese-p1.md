---
title: Can we read Neuralese - p1
description: Experiments testing readable and causal interpretations of latent reasoning and inter-model communication.
date: 2026-11-25
updated: 2026-11-25
label: research · interpretability
format: html
attribution: used gpt-6 luna assistance in writing and grammer checks
---

  <section aria-labelledby="what-is-neuralese">
    <h2 id="what-is-neuralese">What is neuralese?</h2>
    <p class="lead">Neuralese is information carried in a model’s internal numerical states. It can move between two models, as in Sauers’s <a href="https://x.com/Sauers_/status/2115726641410482580">Neural Twins</a>, or between a queen and workers, as in <a href="https://x.com/schizophyllume/status/2117425191047586213">@schizophyllume’s Neural Bees</a>. It can also move between the hidden reasoning steps of one model.</p>
    <p>These systems make an old interpretability problem concrete. A probe may recover a label from an activation, but the model may use another part of the state, use the same information elsewhere, or ignore the decoded feature entirely. We therefore tested interpretations through their downstream effects.</p>
  </section>

  <aside class="tldr" aria-labelledby="tldr-title">
    <h2 id="tldr-title">TL;DR</h2>
    <ul>
      <li>We asked whether a plain sentence could stand in for a model’s hidden reasoning. Replacing its internal memory with “The total is 12” preserved the correct answer on <strong>124/128</strong> new arithmetic problems.</li>
      <li>But this test could be fooled: <strong>7/8 wrong descriptions</strong> still produced the model’s original answer. Matching the final answer did not prove that the description was true.</li>
      <li>In NeuralBees, swapping one later message transferred an unexpected wrong target in <strong>4/4 opened comparisons</strong>. This showed where the error was carried, but not where it began.</li>
      <li><strong>Conclusion:</strong> a readable internal-state description can influence behavior without faithfully describing the model’s natural computation. Neuralese interpretations therefore need controls that remove alternative routes to the answer and distinguish information that is readable from information the model actually uses.</li>
    </ul>
  </aside>

  <section aria-labelledby="motivation">
    <h2 id="motivation">Why monitor neuralese?</h2>
    <p>Most deployed oversight is black-box: a monitor reads the model’s answer, tool calls and visible actions. This is practical and can catch overt failures, but subtle misbehavior may look like an ordinary mistake once the internal reasoning is hidden.</p>

    <table aria-label="Three levels of model monitoring">
      <thead>
        <tr><th>Monitor</th><th>What it sees</th><th>Main blind spot</th></tr>
      </thead>
      <tbody>
        <tr><td>Black-box</td><td>Outputs, tool calls and actions</td><td>Hidden intent or strategy</td></tr>
        <tr><td>Chain-of-thought</td><td>Visible reasoning traces</td><td>Silent or deliberately shaped reasoning</td></tr>
        <tr><td>White-box</td><td>Internal activations</td><td>States that are readable but misinterpreted</td></tr>
      </tbody>
    </table>

    <p>Chain-of-thought monitoring currently reveals failures that action-only monitoring misses, but it is not a stable window into computation.<sup><a href="#ref-openai-2025">1</a></sup> In OpenAI’s Astra evaluations, action-only monitorability improved over GPT-5.6 Sol, while chain-of-thought and full-context monitorability were generally lower. Astra was also substantially better at controlling the form of its reasoning trace.<sup><a href="#ref-astra">2</a>, <a href="#ref-openai-2026">3</a></sup></p>

    <p>White-box monitoring offers another observation channel when behavior and visible reasoning are incomplete. But an activation is not self-explanatory. A readable report must predict behavior, survive controls and fail where its interpretation says it should. That is the standard tested here.</p>
  </section>

  <section aria-labelledby="codi-experiment">
    <h2 id="codi-experiment">Replacing latent memory with a sentence</h2>
    <p><a href="https://aclanthology.org/2025.emnlp-main.36/">CODI</a> takes six reasoning steps in continuous space before answering. We used arithmetic because the intermediate subtotal could be checked independently. We decoded a candidate subtotal before the first latent input, encoded “The total is N” under a fixed neutral prefix, and moved that six-token KV memory into all six latent positions at every layer.</p>

    <div class="method-flow" aria-label="Experimental method">
      <div class="method-step"><strong>1. Read</strong><p>Decode a candidate subtotal from the frozen actor.</p></div>
      <div class="method-step"><strong>2. Verbalize</strong><p>Express the subtotal as “The total is N” using a fixed neutral prefix.</p></div>
      <div class="method-step"><strong>3. Replace</strong><p>Encode that sentence and place its KV memory in all six latent positions at every layer.</p></div>
      <div class="method-step"><strong>4. Test</strong><p>Compare accuracy with native memory, literal reports, repeated numerals, and content-free text.</p></div>
    </div>

    <p>The prospective test used 128 fresh problems across 16 prompt families and three final operations. Model weights remained frozen.</p>

    <figure>
      <img src="../assets/images/can-we-read-neuralese/01_codi_literal_memory_reconstruction.png" alt="Bar chart showing 128 of 128 correct answers for native memory, 124 of 128 for a literal subtotal report, 104 of 128 for a repeated numeral, and 73 of 128 for content-free text.">
      <figcaption>Literal reconstruction improved accuracy over content-free memory by 39.84 percentage points, with a paired family-bootstrap 95% interval of 30.47 to 49.22 points. The original problem memory remained available.</figcaption>
    </figure>

    <div class="finding">A compact readable report can act as a functional substitute for a much larger latent state in this controlled setting.</div>

    <p>This does not show where CODI naturally computes the subtotal. The readout occurred before the latent steps, and the original problem remained in context.</p>
  </section>

  <section aria-labelledby="verification">
    <h2 id="verification">The correct answer was a weak verifier</h2>
    <p>We initially considered native/reconstructed answer agreement as evidence that the report captured the relevant subtotal. The failure cases broke this rule. Seven of eight arithmetically incorrect reports still produced the native answer.</p>

    <p>We then removed the original source operands. Across three new reader operations applied to 24 opened sources, literal report memory supported 63/72 expected answers, native memory supported 48/72, and content-free memory supported none. Deliberately wrong literal reports drove their supplied wrong arithmetic in 72/72 trials.</p>

    <figure>
      <img src="../assets/images/can-we-read-neuralese/02_codi_verification_and_portability.png" alt="Two-panel figure. The first panel shows answer agreement accepting 117 correct reports and 7 wrong reports while rejecting 3 correct and 1 wrong report. The second shows expected reader answers of 48 of 72 for native memory, 63 of 72 for decoded literal reports, 72 of 72 for gold literal references, and 0 of 72 for content-free memory.">
      <figcaption>The false-acceptance table is post-hoc and contains only eight incorrect reports. The blind-reader test is exploratory and reuses 24 opened source cases.</figcaption>
    </figure>

    <div class="finding caution">Reconstruction success can show that a report is usable without showing that it is true, complete, or faithful to the native computation.</div>

    <p>A second limit appeared in the reconstruction geometry. We decoded 36/36 withheld odd subtotals, but averaging neighboring even-subtotal memories worked in only 1/36 cases. Reading the right label did not tell us how to build the state that the model could use.</p>
  </section>

  <section aria-labelledby="bees">
    <h2 id="bees">Tracing an error through NeuralBees</h2>
    <p>We first calibrated the communication setup on a known flower task. A monitor reported 128/128 fresh forager flowers before the flower token was generated and abstained on 128/128 nurse cases. Rank-four edits at the later decision site redirected 128/128 held-out choices. Simple contrast and PCA baselines matched the proposed methods, so this established a task-specific site rather than a superior general method.</p>

    <p>We then combined swat and hatch events, an out-of-distribution stress test. Adding the hatch changed the guard target in two of six configurations. In one case, the receiver guarded a bee that was absent.</p>

    <p>For the four directed comparisons where the native responses differed, replacing only the later payload associated with the swatted worker transferred the donor’s complete response. Earlier-stage, queen-only and hatch-worker replacements did not.</p>

    <figure>
      <img src="../assets/images/can-we-read-neuralese/03_neuralbees_message_mediation.png" alt="Heatmap showing zero of four donor-action transfers for queen, swatted-worker and hatch-worker payloads at stage zero, and four of four transfers only for the swatted-worker payload at stage one.">
      <figcaption>Opened OOD pilot. The four comparisons come from two selected configurations tested in both directions. A stage-one source payload may contain information relayed from other bees.</figcaption>
    </figure>

    <p>The intervention identifies where the altered target was carried to the receiver. It does not identify where the error originated or establish that the same path generalizes.</p>
  </section>

  <section aria-labelledby="controls">
    <h2 id="controls">Controls that mattered</h2>
    <table>
      <thead>
        <tr><th>Question</th><th>Control</th></tr>
      </thead>
      <tbody>
        <tr><td>Does any six-token memory help?</td><td>Content-free text and repeated numerals</td></tr>
        <tr><td>Does the supplied number affect behavior?</td><td>Gold and deliberately wrong reports</td></tr>
        <tr><td>Can the prompt recover the answer?</td><td>Readers without the original source operands</td></tr>
        <tr><td>Did the intervention itself disturb the model?</td><td>Exact self-replay, shams and full-donor ceilings</td></tr>
        <tr><td>Is decodability enough?</td><td>Matched causal edits, random subspaces and abstention cases</td></tr>
      </tbody>
    </table>
    <p>Uncertainty was computed over prompt families or event configurations, keeping paired conditions together. Perfect finite-sample results do not imply certainty on new tasks or models.</p>
  </section>

  <section class="novelty" aria-labelledby="novelty">
    <h2 id="novelty">What is novel, and what surprised us?</h2>
    <p>The project does not establish a new general translation method. Listener-conditioned neuralese translation, activation reconstruction, causal interchange and text-derived KV memory all have close precedents.<sup><a href="#ref-translating">5</a>–<a href="#ref-notes">7</a></sup></p>

    <p>The contribution is empirical. We tested readable reports as functional interfaces and deliberately searched for cases where successful reconstruction gave the wrong impression.</p>

    <p>Three findings were most surprising. Ordinary language could replace the full latent suffix. Seven wrong reports still passed answer agreement. And the readable surrogate sometimes transferred better than native memory when the reader changed. Better downstream performance therefore did not imply greater faithfulness.</p>

    <div class="finding">The main conclusion is methodological: a neuralese interpretation should earn trust by predicting controlled downstream behavior, including the cases where another route to the answer has been removed.</div>

    <p>We do not yet have a general neuralese translator, a faithful account of latent reasoning, or a monitor for unknown objectives. We have a compact experimental framework for discovering where a readable interpretation stops explaining behavior.</p>
  </section>

  <section class="references" aria-labelledby="references">
    <h2 id="references">References</h2>
    <ol>
      <li id="ref-openai-2025"><a href="https://openai.com/index/chain-of-thought-monitoring/">OpenAI. Detecting misbehavior in frontier reasoning models.</a> 2025.</li>
      <li id="ref-astra"><a href="https://deploymentsafety.openai.com/gpt-6-astra/evaluating-auto-review">OpenAI. GPT-6 Astra System Card: Evaluating Auto-review.</a> 2026.</li>
      <li id="ref-openai-2026"><a href="https://openai.com/safety-alignment/cot-monitorability-model-lifecycle/">Wang et al. What affects chain-of-thought monitorability across the model lifecycle?</a> 2026.</li>
      <li><a href="https://aclanthology.org/2025.emnlp-main.36/">Shen et al. CODI: Compressing Chain-of-Thought into Continuous Space via Self-Distillation.</a> EMNLP 2025.</li>
      <li id="ref-translating"><a href="https://aclanthology.org/P17-1022/">Andreas, Dragan and Klein. Translating Neuralese.</a> ACL 2017.</li>
      <li><a href="https://transformer-circuits.pub/2026/nla/index.html">Fraser-Taliente et al. Natural Language Autoencoders Produce Unsupervised Explanations of LLM Activations.</a> 2026.</li>
      <li id="ref-notes"><a href="https://arxiv.org/abs/2606.17107">Li. Models Take Notes at Prefill: KV Cache Can Be Editable and Composable.</a> 2026.</li>
      <li><a href="https://github.com/toheedakhtar/neuralese">Code, frozen plans and experiment artifacts.</a></li>
    </ol>
  </section>

