# Participant Reliability Assessment

Participant reliability was assessed along three dimensions: **engagement**, **consistency**, and **sensitivity**, implemented via response-time filtering, repeated-image reliability, and consensus-based hit evaluation.

## Engagement (Response Time–based Quality Control)

We assess participant engagement based on response time, aiming to exclude responses unlikely to reflect sufficient perceptual and decision-making effort for complex compositional images.

1. **Long-tail trimming**:

   $$
   RT_{i,\text{clean}} = \{ rt \mid rt \in RT_i,\ rt \leq \mu_i + 3\sigma_i \}
   $$

2. **Global time threshold**:

   $$
   T_{\text{fast}} = \min\left( Q_{25}(RT_{\text{all},\text{clean}}),\ 10 \right)
   $$

3. **Valid participant screening**:

   $$
   \mathcal{P}_{\text{valid}} = \{ i \mid \overline{RT}_{i,\text{clean}} \geq T_{\text{fast}} \}
   $$

## Consistency (Intra-rater Reliability)

We evaluate individual judgment consistency using repeated image pairs embedded in the experiment:

1. For each participant $i$ and repeated pair $j$, assign $C_{i,j}=0$ if $g_{i,j}^{(1)} \neq g_{i,j}^{(2)}$.
2. If $g_{i,j}^{(1)} = g_{i,j}^{(2)}$, set $C_{i,j}=1$ when $g_{i,j}^{(1)}=g_{i,j}^{(2)}=\text{no flaw}$.
3. If $g_{i,j}^{(1)} = g_{i,j}^{(2)}=\text{flaw}$, set $C_{i,j}=1$ if $\exists p\in L_{i,j}^{(1)}, q\in L_{i,j}^{(2)}$ such that $\|p-q\|<\varepsilon$, otherwise $C_{i,j}=0$.
4. The overall reliability score for participant $i$ is calculated as:

$$
S_i = \frac{1}{|J_i|}\sum_{j\in J_i} C_{i,j}, \quad \|p-q\|=\sqrt{(x_p-x_q)^2+(y_p-y_q)^2}
$$

## Sensitivity (Consensus-Based Hit Rate)

We evaluate participant sensitivity based on rule-based image categorization and category-specific hit criteria derived from group-level consensus.

1. **Image categorization (group level):**
   - For each image $j$, assign category $\mathcal{C}_j \leftarrow A$ if more than 50% of participants select *no flaw*.
   - Otherwise, define $G_j$ as $>$50% of participants reporting a global flaw or annotating at least three local flaw points ($|L_{*,j}| \ge 3$), and $L_j$ as $>$50% of participants annotating at least one local flaw point ($|L_{*,j}| \ge 1$).
   - Then assign $\mathcal{C}_j \in \{B,C,D,E\}$ according to the binary indicator pair $(G_j, L_j)$.

2. **High-consensus region construction:**
   - Aggregate all local flaw annotations $L_{*,j}$ across participants into grayscale maps for each image $j$, and extract continuous contours of annotation density above a predefined threshold $\tau$ to form high-consensus regions.

3. **Participant hit computation:**
   - For each participant $i$, compute a binary hit indicator $h_{i,j}$ for each image $j$ (with $\mathcal{C}_j \neq E$) following category-specific hit rules. The participant's sensitivity score $H_i$ is then calculated as the weighted mean of all valid $h_{i,j}$ values.

**Category and Hit Definitions:**

- **Category A (No-flaw consensus):** Hit when *no flaw* is selected.
- **Category B (Global-only flaw):** Hit when a global flaw is reported or $|L_{i,j}| \ge 3$.
- **Category C (Local-only flaw):** Hit when $\exists\,p \in L_{i,j}$ within a high-consensus region.
- **Category D (Global+local flaw):** Hit when Category B or C criteria are satisfied.
- **Category E (Ambiguous images):** Excluded from sensitivity evaluation.

$$
\begin{aligned}
h_{i,j} &=
\begin{cases}
1, & \mathcal{C}_j=A \land g_{i,j}=\text{no flaw}, \\
1, & \mathcal{C}_j=B \land \bigl(g_{i,j}=\text{flaw} \lor |L_{i,j}| \geq 3\bigr), \\
1, & \mathcal{C}_j=C \land \exists p\in L_{i,j}: p\in \text{high-consensus region}, \\
1, & \mathcal{C}_j=D \land (h_{i,j}^{(B)}=1 \lor h_{i,j}^{(C)}=1), \\
0, & \text{otherwise}, \\
\mathrm{NA}, & \mathcal{C}_j=E,
\end{cases} \\[4pt]
H_i &=
\frac{\sum_{j: \mathcal{C}_j \neq E} w_j \cdot h_{i,j}}
{\sum_{j: \mathcal{C}_j \neq E} w_j}
\end{aligned}
$$
