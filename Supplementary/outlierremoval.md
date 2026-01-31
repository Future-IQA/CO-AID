# Participant Reliability Assessment

Participant reliability was assessed along three dimensions: **engagement**, **consistency**, and **sensitivity**, implemented via response-time filtering, repeated-image reliability, and consensus-based hit evaluation.

## Engagement (Response Time–based Quality Control)

We assess participant engagement based on response time, aiming to exclude responses unlikely to reflect sufficient perceptual and decision-making effort for complex compositional images.

1. **Long-tail trimming**:

   RT_{i,clean} = { rt | rt in RT_i, rt <= mu_i + 3*sigma_i }

2. **Global time threshold**:

   T_fast = min( Q_25(RT_all,clean), 10 )

3. **Valid participant screening**:

   P_valid = { i | avg_RT_{i,clean} >= T_fast }

## Consistency (Intra-rater Reliability)

We evaluate individual judgment consistency using repeated image pairs embedded in the experiment:

1. For each participant i and repeated pair j, assign C_{i,j}=0 if g_{i,j}^{(1)} != g_{i,j}^{(2)}.
2. If g_{i,j}^{(1)} = g_{i,j}^{(2)}, set C_{i,j}=1 when both are "no flaw".
3. If both are "flaw", set C_{i,j}=1 if there exists p in L_{i,j}^{(1)}, q in L_{i,j}^{(2)} such that |p-q|<epsilon, otherwise C_{i,j}=0.
4. The overall reliability score for participant i is:

   S_i = (1/|J_i|) * sum_{j in J_i} C_{i,j},   |p-q|=sqrt((x_p-x_q)^2+(y_p-y_q)^2)

## Sensitivity (Consensus-Based Hit Rate)

We evaluate participant sensitivity based on rule-based image categorization and category-specific hit criteria derived from group-level consensus.

1. **Image categorization (group level):**
   - For each image j, assign category C_j <- A if more than 50% of participants select *no flaw*.
   - Otherwise, define G_j as >50% of participants reporting a global flaw or annotating at least three local flaw points (|L_{*,j}| >= 3), and L_j as >50% of participants annotating at least one local flaw point (|L_{*,j}| >= 1).
   - Then assign C_j in {B,C,D,E} according to the binary indicator pair (G_j, L_j).

2. **High-consensus region construction:**
   - Aggregate all local flaw annotations L_{*,j} across participants into grayscale maps for each image j, and extract continuous contours of annotation density above a predefined threshold tau to form high-consensus regions.

3. **Participant hit computation:**
   - For each participant i, compute a binary hit indicator h_{i,j} for each image j (with C_j != E) following category-specific hit rules. The participant's sensitivity score H_i is then calculated as the weighted mean of all valid h_{i,j} values.

**Category and Hit Definitions:**

- **Category A (No-flaw consensus):** Hit when *no flaw* is selected.
- **Category B (Global-only flaw):** Hit when a global flaw is reported or |L_{i,j}| >= 3.
- **Category C (Local-only flaw):** Hit when there exists p in L_{i,j} within a high-consensus region.
- **Category D (Global+local flaw):** Hit when Category B or C criteria are satisfied.
- **Category E (Ambiguous images):** Excluded from sensitivity evaluation.

**Hit rule summary:**

    h_{i,j} =
      1, if (C_j=A and g_{i,j}=no flaw)
      1, if (C_j=B and (g_{i,j}=flaw or |L_{i,j}| >= 3))
      1, if (C_j=C and exists p in L_{i,j}: p in high-consensus region)
      1, if (C_j=D and (h_{i,j}^{(B)}=1 or h_{i,j}^{(C)}=1))
      0, otherwise
      NA, if C_j=E

    H_i = sum_j (w_j * h_{i,j}) / sum_j w_j   (for all j with C_j != E)

*Note: For full math rendering, use Jupyter, Typora, HackMD, or browser plugins that support KaTeX/MathJax.*

# Outlier Removal
To ensure the reliability of the analyzed data, participants were removed based on the three evaluation dimensions described above. Only those meeting the criteria across all three dimensions were retained.
！[Outlier removal](outlier.png) illustrates the distribution of participant scores across the three evaluation dimensions after outlier removal.
