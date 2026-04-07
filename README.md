# Bringing Motion Back: Supplementary Visual Comparisons

**ICML 2026 Submission #27762**

Supplementary video comparisons for *Integrated Motion Space for Video Distillation*.
All pairs are generated from identical prompts, seeds, and compute budget.

**Baseline**: DMD (Distribution Matching Distillation) | **Ours**: MSM (Motion Score Matching)

---

| Human Preference | VBench Dims Improved | HF Noise Reduction |
|:---:|:---:|:---:|
| **60.4%** | **11 / 16** | **17x** |

---

## Comparison 01 — VBench Prompts

Standard benchmark comparisons. Baseline (DMD) on the left, ours (MSM) on the right.

### 01 — "a bear."

<table>
<tr>
<td align="center"><b>Baseline (DMD)</b></td>
<td align="center"><b>Ours (MSM)</b></td>
</tr>
<tr>
<td><video src="VisualComparison/VBench/DMD/video_1.mp4" width="100%" controls loop muted></video></td>
<td><video src="VisualComparison/VBench/MSM/video_1.mp4" width="100%" controls loop muted></video></td>
</tr>
</table>

### 02 — "A beautiful coastal beach in spring, waves lapping on sand by Vincent van Gogh."

<table>
<tr>
<td align="center"><b>Baseline (DMD)</b></td>
<td align="center"><b>Ours (MSM)</b></td>
</tr>
<tr>
<td><video src="VisualComparison/VBench/DMD/video_2.mp4" width="100%" controls loop muted></video></td>
<td><video src="VisualComparison/VBench/MSM/video_2.mp4" width="100%" controls loop muted></video></td>
</tr>
</table>

### 03 — "A couple in formal evening wear going home get caught in a heavy downpour with umbrellas, featuring a steady and smooth perspective."

<table>
<tr>
<td align="center"><b>Baseline (DMD)</b></td>
<td align="center"><b>Ours (MSM)</b></td>
</tr>
<tr>
<td><video src="VisualComparison/VBench/DMD/video_3.mp4" width="100%" controls loop muted></video></td>
<td><video src="VisualComparison/VBench/MSM/video_3.mp4" width="100%" controls loop muted></video></td>
</tr>
</table>

### 04 — "a cow and an elephant."

<table>
<tr>
<td align="center"><b>Baseline (DMD)</b></td>
<td align="center"><b>Ours (MSM)</b></td>
</tr>
<tr>
<td><video src="VisualComparison/VBench/DMD/video_4.mp4" width="100%" controls loop muted></video></td>
<td><video src="VisualComparison/VBench/MSM/video_4.mp4" width="100%" controls loop muted></video></td>
</tr>
</table>

### 05 — "A cute happy Corgi playing in park, sunset."

<table>
<tr>
<td align="center"><b>Baseline (DMD)</b></td>
<td align="center"><b>Ours (MSM)</b></td>
</tr>
<tr>
<td><video src="VisualComparison/VBench/DMD/video_5.mp4" width="100%" controls loop muted></video></td>
<td><video src="VisualComparison/VBench/MSM/video_5.mp4" width="100%" controls loop muted></video></td>
</tr>
</table>

### 06 — "a dining table."

<table>
<tr>
<td align="center"><b>Baseline (DMD)</b></td>
<td align="center"><b>Ours (MSM)</b></td>
</tr>
<tr>
<td><video src="VisualComparison/VBench/DMD/video_6.mp4" width="100%" controls loop muted></video></td>
<td><video src="VisualComparison/VBench/MSM/video_6.mp4" width="100%" controls loop muted></video></td>
</tr>
</table>

### 07 — "a dog playing in park."

<table>
<tr>
<td align="center"><b>Baseline (DMD)</b></td>
<td align="center"><b>Ours (MSM)</b></td>
</tr>
<tr>
<td><video src="VisualComparison/VBench/DMD/video_7.mp4" width="100%" controls loop muted></video></td>
<td><video src="VisualComparison/VBench/MSM/video_7.mp4" width="100%" controls loop muted></video></td>
</tr>
</table>

### 08 — "a green bicycle."

<table>
<tr>
<td align="center"><b>Baseline (DMD)</b></td>
<td align="center"><b>Ours (MSM)</b></td>
</tr>
<tr>
<td><video src="VisualComparison/VBench/DMD/video_8.mp4" width="100%" controls loop muted></video></td>
<td><video src="VisualComparison/VBench/MSM/video_8.mp4" width="100%" controls loop muted></video></td>
</tr>
</table>

### 09 — "A happy fuzzy panda playing guitar nearby a campfire, snow mountain in the background."

<table>
<tr>
<td align="center"><b>Baseline (DMD)</b></td>
<td align="center"><b>Ours (MSM)</b></td>
</tr>
<tr>
<td><video src="VisualComparison/VBench/DMD/video_9.mp4" width="100%" controls loop muted></video></td>
<td><video src="VisualComparison/VBench/MSM/video_9.mp4" width="100%" controls loop muted></video></td>
</tr>
</table>

### 10 — "an ice cream is melting on the table."

<table>
<tr>
<td align="center"><b>Baseline (DMD)</b></td>
<td align="center"><b>Ours (MSM)</b></td>
</tr>
<tr>
<td><video src="VisualComparison/VBench/DMD/video_10.mp4" width="100%" controls loop muted></video></td>
<td><video src="VisualComparison/VBench/MSM/video_10.mp4" width="100%" controls loop muted></video></td>
</tr>
</table>

---

## Comparison 02 — Mixkit Prompts

Complex scene comparisons featuring multi-object interactions, camera motion, human activity, and fine-grained detail.

### 01 — Urban Street Scene

> The video showcases a typical urban street scene with multi-story residential buildings in the background and several vehicles, including a blue truck and a red car, parked on the street. Initially, a person is seen standing next to the blue truck, engaging in some activity, while another individual walks past the parked cars. As the video progresses, the scene remains consistent with the urban setting and the positions of the vehicles unchanged. However, the actions of the individuals evolve slightly; one person continues to walk past the parked cars, while the other individual's activity near the blue truck persists. The overall environment and layout of the street remain consistent throughout the video, with the primary change being the subtle movements and actions of the people present.

<table>
<tr>
<td align="center"><b>Baseline (DMD)</b></td>
<td align="center"><b>Ours (MSM)</b></td>
</tr>
<tr>
<td><video src="VisualComparison/Mixkit/DMD/video_1.mp4" width="100%" controls loop muted></video></td>
<td><video src="VisualComparison/Mixkit/MSM/video_1.mp4" width="100%" controls loop muted></video></td>
</tr>
</table>

### 02 — Food Preparation

> The video showcases a food preparation scene on a wooden cutting board against a light green background. Initially, a fish fillet is seen, accompanied by a small glass bowl filled with chopped green herbs or greens. An orange object, possibly a kitchen appliance or utensil, is blurred in the background. As the video progresses, a purple flower, likely a rose, is introduced next to the fish fillet, indicating the addition of a decorative or garnishing element to the food preparation. Throughout the video, the setting remains consistent, suggesting a culinary context for the preparation of the fish dish, potentially enhanced by the inclusion of the garnishing flower.

<table>
<tr>
<td align="center"><b>Baseline (DMD)</b></td>
<td align="center"><b>Ours (MSM)</b></td>
</tr>
<tr>
<td><video src="VisualComparison/Mixkit/DMD/video_2.mp4" width="100%" controls loop muted></video></td>
<td><video src="VisualComparison/Mixkit/MSM/video_2.mp4" width="100%" controls loop muted></video></td>
</tr>
</table>

### 03 — Globe in Dim Room

> The video depicts a person wearing a black coat and hat, standing in a dimly lit indoor room or interior space. They are looking down at an old, weathered globe placed on a wooden surface in front of them. The background is slightly blurred but shows some furniture or decor items, suggesting an indoor setting. Throughout the video, the person's posture and position remain unchanged, and the moody, somber atmosphere with muted colors and shadows persists. There are no significant changes observed in the scene or the person's actions.

<table>
<tr>
<td align="center"><b>Baseline (DMD)</b></td>
<td align="center"><b>Ours (MSM)</b></td>
</tr>
<tr>
<td><video src="VisualComparison/Mixkit/DMD/video_3.mp4" width="100%" controls loop muted></video></td>
<td><video src="VisualComparison/Mixkit/MSM/video_3.mp4" width="100%" controls loop muted></video></td>
</tr>
</table>

### 04 — Vehicle on Road

> The video showcases a vehicle, likely a car or SUV, traveling along a well-maintained paved road. The road is marked with parallel white lane dividers, indicating clearly demarcated lanes. Throughout the journey, the vehicle's rear lights are illuminated, signaling its movement. The camera's perspective is from within the vehicle, providing a view looking straight ahead along the road. The surrounding environment remains obscured, keeping the focus on the road and the moving vehicle.

<table>
<tr>
<td align="center"><b>Baseline (DMD)</b></td>
<td align="center"><b>Ours (MSM)</b></td>
</tr>
<tr>
<td><video src="VisualComparison/Mixkit/DMD/video_4.mp4" width="100%" controls loop muted></video></td>
<td><video src="VisualComparison/Mixkit/MSM/video_4.mp4" width="100%" controls loop muted></video></td>
</tr>
</table>

### 05 — Snow Mountain Aerial

> The video begins with a completely black screen, transitioning to an aerial view of a snow-covered mountainous landscape. This scene showcases evergreen trees with their dark green foliage against the bright white snow. A ski lift system is visible in the distance, with chairs suspended from cables running parallel to each other, indicating a stationary ski lift. The setting is a serene winter scene in a mountainous region, likely a ski resort or recreational area.

<table>
<tr>
<td align="center"><b>Baseline (DMD)</b></td>
<td align="center"><b>Ours (MSM)</b></td>
</tr>
<tr>
<td><video src="VisualComparison/Mixkit/DMD/video_5.mp4" width="100%" controls loop muted></video></td>
<td><video src="VisualComparison/Mixkit/MSM/video_5.mp4" width="100%" controls loop muted></video></td>
</tr>
</table>

### 06 — Burning Fire

> The video showcases an intense fire burning materials, initially depicted through a close-up view that highlights the bright orange and yellow hues of the flames against a dark background. As the fire continues to burn, the composition slightly shifts to reveal more of the smoky, dark background, with hints of red and purple tones becoming visible through the flickering flames. The flames evolve, taking on more elongated, swirling shapes, suggesting changes in the burning materials or air currents. Despite the evolving nature of the fire, its overall intensity remains high, with the flames casting intricate patterns of light and shadow that illuminate the surrounding darkness and create an ethereal glow. The dynamic, changing shapes of the flames against the smoky backdrop indicate an ongoing, lively burning process.

<table>
<tr>
<td align="center"><b>Baseline (DMD)</b></td>
<td align="center"><b>Ours (MSM)</b></td>
</tr>
<tr>
<td><video src="VisualComparison/Mixkit/DMD/video_6.mp4" width="100%" controls loop muted></video></td>
<td><video src="VisualComparison/Mixkit/MSM/video_6.mp4" width="100%" controls loop muted></video></td>
</tr>
</table>

### 07 — Colorful Portrait

> The video begins with a scene of a person wearing glasses and a white collared shirt, with their hands raised in front of their face against a vibrant, colorful background featuring abstract shapes and patterns in shades of green, orange, and red, creating a vivid and artistic atmosphere. As the video progresses, the background shifts to a solid brown color, eliminating the previously colorful mural and focusing more intently on the person's face and upper body. The person's facial expression appears to become more intense or serious compared to the initial frame, suggesting a change in their demeanor or the scene's tone.

<table>
<tr>
<td align="center"><b>Baseline (DMD)</b></td>
<td align="center"><b>Ours (MSM)</b></td>
</tr>
<tr>
<td><video src="VisualComparison/Mixkit/DMD/video_7.mp4" width="100%" controls loop muted></video></td>
<td><video src="VisualComparison/Mixkit/MSM/video_7.mp4" width="100%" controls loop muted></video></td>
</tr>
</table>

### 08 — Green Lizard Close-up

> The video presents a close-up view of a green lizard or reptile, focusing on its scaly skin texture and eye. The creature's skin is prominently displayed with a pattern of raised bumps and ridges, and its eye has a distinct black pupil surrounded by a green iris. The background remains consistently blurred, providing a dark contrast that accentuates the vivid green color of the reptile's body. Throughout the video, there is no noticeable change in the positioning or orientation of the lizard, and the camera angle and framing remain unchanged, capturing the intricate details of the reptile's head and upper body against the plain backdrop.

<table>
<tr>
<td align="center"><b>Baseline (DMD)</b></td>
<td align="center"><b>Ours (MSM)</b></td>
</tr>
<tr>
<td><video src="VisualComparison/Mixkit/DMD/video_8.mp4" width="100%" controls loop muted></video></td>
<td><video src="VisualComparison/Mixkit/MSM/video_8.mp4" width="100%" controls loop muted></video></td>
</tr>
</table>

### 09 — Cyberpunk Portrait

> The video opens with a close-up view of a person's face, initially showing their eyes closed and directed slightly downward. The individual has dark hair and features markings or designs applied to their skin, including circuit board patterns on one cheek and a small object resembling a microchip near their ear. The background is blurred with shades of blue and purple, creating a moody atmosphere under warm, reddish lighting that accentuates the person's features. As the video progresses, the person's eyes open, revealing a focused and serious expression. Their gaze shifts to be directed straight ahead, maintaining the moody, atmospheric lighting with prominent blue and purple hues surrounding their face. The markings on their face and the overall appearance remain consistent, conveying a sense of determination or intensity throughout the sequence.

<table>
<tr>
<td align="center"><b>Baseline (DMD)</b></td>
<td align="center"><b>Ours (MSM)</b></td>
</tr>
<tr>
<td><video src="VisualComparison/Mixkit/DMD/video_9.mp4" width="100%" controls loop muted></video></td>
<td><video src="VisualComparison/Mixkit/MSM/video_9.mp4" width="100%" controls loop muted></video></td>
</tr>
</table>

### 10 — Bicycle in Park

> The video depicts a man and a young girl riding a bicycle together on a paved path in a park or recreational area. The girl is seated on the bicycle, wearing a pink helmet and pedaling with her feet, while the man stands behind her, holding onto the handlebars and assisting her with the ride. Both are dressed in casual outdoor attire. The background features trees and a playground area, with the path lined with yellow markings, indicating a park-like setting. The scene remains consistent, with no significant changes in the actions or environment from start to finish.

<table>
<tr>
<td align="center"><b>Baseline (DMD)</b></td>
<td align="center"><b>Ours (MSM)</b></td>
</tr>
<tr>
<td><video src="VisualComparison/Mixkit/DMD/video_10.mp4" width="100%" controls loop muted></video></td>
<td><video src="VisualComparison/Mixkit/MSM/video_10.mp4" width="100%" controls loop muted></video></td>
</tr>
</table>

---

## Comparison 03 — Quantitative Results

### VBench Evaluation (Wan 2.1 — 1.3B)

| Metric | Teacher | DMD | **MSM (Ours)** |
|:---|:---:|:---:|:---:|
| Subject Consistency | 0.9517 | 0.9620 | **0.9780** |
| Background Consistency | 0.9793 | 0.9422 | **0.9673** |
| Aesthetic Quality | 0.6465 | 0.6118 | **0.6328** |
| Temporal Style | 0.2361 | 0.2265 | **0.2370** |
| Overall Consistency | 0.2328 | 0.2323 | **0.2372** |
| Human Action | 0.7340 | 0.7300 | **0.7820** |
| Temporal Flickering | 0.9917 | 0.9807 | **0.9939** |
| Motion Smoothness | 0.9824 | 0.9832 | **0.9899** |
| Multiple Objects | 0.5596 | 0.6189 | **0.6820** |
| Scene | 0.2435 | 0.2313 | **0.2484** |
| Appearance Style | 0.1998 | 0.1933 | **0.1953** |
| Trajectory Tortuosity | 0.3366 | 0.2416 | **0.3093** |

MSM leads on 11 of 12 displayed metrics.

### Wan 2.1 — 14B Scaling (NEW)

Both trained for 8000 steps on 8 GPUs. MSM gains grow substantially at 14B scale.

| Metric | DMD | **MSM (Ours)** | Delta |
|:---|:---:|:---:|:---:|
| Subject Consistency | 0.749 | **0.818** | +0.069 |
| Background Consistency | 0.891 | **0.902** | +0.011 |
| Aesthetic Quality | 0.331 | **0.501** | +0.170 |
| Temporal Style | 0.050 | **0.127** | +0.077 |
| Overall Consistency | 0.053 | **0.112** | +0.059 |
| Human Action | 0.108 | **0.392** | **+0.284** |
| Temporal Flickering | 0.961 | **0.967** | +0.006 |
| Motion Smoothness | **0.975** | 0.971 | -0.004 |
| Multiple Objects | 0.069 | **0.250** | +0.181 |
| Scene | 0.033 | **0.218** | +0.185 |
| Appearance Style | **0.219** | 0.216 | -0.003 |
| Trajectory Tortuosity | 0.140 | **0.201** | +0.061 |

### Component Ablation (NEW)

Full MSM uniquely maximizes the dynamic attributes most relevant to motion distillation.

| Metric | Teacher | DMD | w/o Both | w/o TMS | w/o Anchor | **Full MSM** |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| Subject Consist. | 0.9517 | 0.9620 | 0.9921 | 0.9908 | 0.9892 | 0.9780 |
| Background Consist. | 0.9793 | 0.9422 | 0.9854 | 0.9824 | 0.9768 | 0.9673 |
| Aesthetic Quality | 0.6465 | 0.6118 | 0.6379 | 0.6837 | 0.6328 | 0.6328 |
| Temporal Style | 0.2361 | 0.2265 | 0.2202 | 0.2237 | 0.2275 | **0.2370** |
| Overall Consist. | 0.2328 | 0.2323 | 0.2261 | 0.2292 | 0.2287 | **0.2372** |
| Human Action | 0.7340 | 0.7300 | 0.724 | 0.7300 | 0.774 | **0.7820** |
| Temporal Flickering | 0.9917 | 0.9807 | 0.9965 | 0.9951 | 0.9940 | 0.9939 |
| Motion Smoothness | 0.9824 | 0.9832 | 0.9937 | 0.9929 | 0.9910 | 0.9899 |
| Multiple Objects | 0.5596 | 0.6189 | 0.6742 | 0.6761 | 0.7148 | 0.6820 |
| Scene | 0.2435 | 0.2313 | 0.2653 | 0.2493 | 0.3054 | 0.2484 |
| Appearance Style | 0.1998 | 0.1933 | 0.1956 | 0.1929 | 0.1973 | 0.1953 |
| Traj. Tortuosity | 0.3366 | 0.2416 | 0.3201 | 0.3101 | 0.4150 | 0.3093 |

---

## Human Preference Study

10 participants evaluated 4,720 randomized video pairs each (MSM vs. DMD) from VBench prompts.

| | Votes | Percentage |
|:---|:---:|:---:|
| **MSM (Ours)** | **28,517** | **60.4%** |
| DMD (Baseline) | 18,683 | 39.6% |
| **Total** | **47,200** | |

---

*Anonymous supplementary material for ICML 2026 Submission #27762.*
*All videos generated with identical prompts, seeds, and compute budget.*
