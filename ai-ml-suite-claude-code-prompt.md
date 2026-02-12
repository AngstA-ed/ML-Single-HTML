# AI/ML Interactive Learning Suite — Claude Code Build Prompt

## Project Overview

Build a complete suite of **self-contained, single-file HTML interactive explorations** for a high school Introduction to AI Concepts and Introduction to Machine Learning course. These will be used by students of **widely varying abilities** (from struggling readers to AP-level), so every module must be approachable, visual-first, and jargon-light while still being technically accurate.

**Deployment constraints:**
- Each module = ONE self-contained `.html` file (inline CSS + JS, no build step)
- Must work in any modern browser (Chrome, Edge, Safari, Firefox)
- No sign-in, no accounts, no server required
- Will be hosted on SharePoint/OneDrive and shared via link
- External CDN imports are OK (Google Fonts, D3.js, Three.js, Chart.js, etc.)
- Must be mobile-friendly (responsive) since some students use phones
- No localStorage or sessionStorage (just in-memory state)

**Target audience:** Grades 10–12 high school students. Mixed abilities. Many are encountering these concepts for the first time. Assume zero math beyond basic algebra. Use analogies, visual metaphors, and interactivity over equations.

---

## Design System (apply consistently across ALL modules)

### Visual Identity
- **Font pairing:** Space Mono (headings/code/data) + DM Sans (body text) — import from Google Fonts
- **Dark theme** with these CSS variables:

```css
:root {
  --dark: #1A1B2E;
  --dark-alt: #252640;
  --teal: #00B4D8;
  --mint: #48E5C2;
  --cream: #F0F0F0;
  --white: #FFFFFF;
  --muted: #9B9DB7;
  --code-bg: #2D2E45;
  --warm: #FF6B6B;
  --gold: #FFBE0B;
  --purple: #A78BFA;
}
```

- Cards with `background: var(--dark-alt)`, subtle borders (`rgba(255,255,255,0.06)`), and soft shadows
- Accent color-coded left borders on highlight boxes
- Sticky top navigation with tabbed sections within each module
- Smooth fade-in animations on section transitions
- All interactive controls should be large, touch-friendly (min 44px tap targets)

### UX Principles
- **Every concept gets an analogy FIRST**, then the technical explanation
- **Interactive before passive** — let students manipulate something before reading about it
- **Progressive disclosure** — start simple, let them click/expand for more depth
- **Immediate visual feedback** on every interaction
- **No dead ends** — every section has a "try it" element
- **Consistent navigation** — sticky tab bar at top, same pattern in every module
- **Encouraging language** — never say "simple" or "just" (implies it should be easy). Use "Let's explore..." and "Notice how..."
- **Color-coded concepts** — use the same colors for the same concepts across modules (e.g., teal for "model/process", gold for "data/input", warm/red for "error/loss", mint for "output/result", purple for "attention/focus")

### Accessibility
- All interactive elements keyboard-navigable
- Sufficient color contrast (don't rely on color alone)
- Alt text concept embedded in visual labels
- Works reasonably at 200% zoom

---

## The Modules (build each as a separate HTML file)

### Module 1: `microgpt-explorer.html` — Inside microGPT
**Based on:** Andrej Karpathy's microgpt.py (Feb 2026 gist)
**Concept:** Complete walkthrough of a working GPT language model

**Sections/tabs:**
1. **Overview** — What microGPT is, what it does (trains on names, generates new ones), the 6 building blocks as clickable cards
2. **Tokenizer** — Interactive: type any name, see it tokenized character-by-character with BOS/EOS tokens and numeric IDs. Show the full vocabulary table. Compare to ChatGPT's subword tokenization.
3. **Autograd Engine** — Interactive: two sliders (a, b) showing c = a × b with live gradient computation. Explain the chain rule with the "blindfolded free throw" analogy. Show how Value class wraps numbers.
4. **Architecture** — Clickable flow diagram: Token Embedding → Position Embedding → RMSNorm → Multi-Head Attention → MLP → Output Logits. Click each block for a plain-English explanation.
5. **Attention** — Interactive attention heatmap. Dropdown to select different names. "Randomize" button generates new softmax-valid attention weights. Explain Q/K/V with Google Search analogy.
6. **Training** — Simulated training loop with "Train 1 Step" / "Train 50 Steps" / "Reset" buttons. Live loss chart (canvas) showing loss decreasing from ~3.3 (random) toward ~1.5-2.0 with realistic noise. Stats showing step count, current loss, learning rate decay.
7. **Generation** — "Generate" button that creates names character-by-character with 500ms delay per character. Show probability bar chart at each step (top 10 candidates). "Generate 5" for batch output. Generated names accumulate in a history area.
8. **Compare** — Side-by-side table: microGPT vs ChatGPT (parameters, training data, vocabulary, context window, training time, capabilities). Emphasis: "same algorithm, different scale."

---

### Module 2: `neural-network-playground.html` — Neural Network Playground
**Concept:** Build and train a tiny neural network to classify 2D points

**Sections/tabs:**
1. **What is a Neural Network?** — Analogy: a team of decision-makers, each looking at the problem differently, then voting. Interactive: show a single neuron computing weighted sum → activation.
2. **Build Your Network** — Canvas showing a 2D scatterplot with two classes (circles vs squares, or two colors). Controls to:
   - Choose dataset shape: circle, XOR, spiral, two blobs, moon shapes
   - Add/remove hidden layers (1-3)
   - Add/remove neurons per layer (1-8)
   - Choose activation function: ReLU, Sigmoid, Tanh (with visual of each function)
3. **Watch It Learn** — Play/pause/step training. The 2D background fills with a color gradient showing the decision boundary in real time. Show loss chart decreasing. Display epoch counter and accuracy.
4. **Experiment** — Guided challenges:
   - "Can you classify the circle dataset with just 1 neuron?" (No — shows why we need hidden layers)
   - "What happens with too many neurons?" (Overfitting visualization)
   - "Try the spiral — what's the minimum network that works?"
5. **Inside a Neuron** — Zoom into one neuron. Show weights as adjustable sliders, bias as a slider, activation function graph. Live output as inputs change.

**Technical implementation:** Use a small JS neural network (forward pass + backprop) running in-browser. Decision boundary rendered on canvas by evaluating the network at a grid of points. Training runs in requestAnimationFrame loop.

---

### Module 3: `tokenizer-lab.html` — Tokenizer Lab
**Concept:** See how AI models break text into tokens — and why it matters

**Sections/tabs:**
1. **Why Tokenize?** — Analogy: computers can't read words like humans. They need a "codebook" that translates text into numbers. Interactive: type a sentence, see it broken into characters, words, and subwords side by side.
2. **Character Level** — Type text, see each character become a token with its ID. Show vocab size (~100 for English). Highlight: simple but inefficient — "the" takes 3 tokens every time.
3. **Word Level** — Same text split into words. Show vocab size problem: every misspelling, name, or new word is unknown. Interactive: type a made-up word and watch it become `<UNK>`.
4. **BPE (Byte Pair Encoding)** — The core algorithm used by GPT. Step-by-step animation:
   - Start with characters
   - Find most common pair
   - Merge them into a new token
   - Repeat
   - Students control the "merge" button to step through manually
5. **Token Counter** — Paste any text, see token count at different vocab sizes. Show how "inefficient" tokenization of non-English text or code leads to more tokens (and costs more to process). Discuss fairness implications.
6. **Compare** — Same sentence tokenized 3 ways side by side with token counts. Key insight: subword is the sweet spot between character (too many tokens) and word (too many unknowns).

---

### Module 4: `gradient-descent-mountain.html` — Gradient Descent Mountain
**Concept:** Visualize optimization as a ball rolling downhill on a landscape

**Sections/tabs:**
1. **The Idea** — Analogy: You're lost in a hilly landscape in thick fog. You can only feel the slope under your feet. How do you find the lowest valley? You step downhill. That's gradient descent.
2. **2D Explorer** — A curve (loss function) displayed as a line graph. Student clicks anywhere to place a "ball." The ball rolls downhill via gradient descent. Controls for:
   - Learning rate slider (too small = slow, too big = overshoots and bounces)
   - Show/hide the gradient arrow at current position
   - Choose function shape: simple bowl, multiple valleys (local minima), flat regions, sharp cliffs
3. **3D Mountain** — A 3D surface (using Three.js or canvas 3D) showing a loss landscape. Drop a ball and watch it descend. Rotate/zoom the view. Shows the path traced by the optimizer.
4. **Optimizer Race** — Same landscape, but 3-4 balls racing simultaneously:
   - Basic gradient descent (slow and steady)
   - SGD with momentum (builds up speed)
   - Adam (smart and adaptive)
   - Show why Adam usually wins
5. **Learning Rate Exploration** — An interactive where students set the learning rate and watch what happens:
   - Too small (0.001): barely moves
   - Just right (0.01): smooth convergence
   - Too big (1.0): bounces wildly, never converges
   - Way too big (10.0): flies off the chart — explosion!
6. **Connect to AI** — Explain that the "landscape" is the loss function, the "position" is the model's weights, and "downhill" means reducing error. Every AI training run is doing this in millions of dimensions.

---

### Module 5: `attention-explorer.html` — Attention Sentence Explorer
**Concept:** See how Transformer attention works on real sentences

**Sections/tabs:**
1. **What is Attention?** — Analogy: When you read "The cat sat on the mat because IT was tired" — you instantly know "it" refers to "the cat." Your brain does attention naturally. Transformers learn to do this with math.
2. **Word Attention** — Type a sentence. See an interactive attention heatmap (matrix) showing which words attend to which. Hover over any word to highlight what it "focuses on." Use pre-computed plausible attention patterns (not random — simulate realistic patterns where pronouns attend to nouns, adjectives attend to their nouns, etc.).
3. **Multi-Head View** — Same sentence, but show 4 different attention heads side by side. Each head learns different patterns:
   - Head 1: positional (nearby words)
   - Head 2: syntactic (subject-verb)
   - Head 3: semantic (pronoun-referent)
   - Head 4: general/distributed
4. **Q/K/V Breakdown** — Interactive Google Search analogy. A word is selected as the "query." All other words show their "key" (relevance score). The resulting attention-weighted "value" combination is shown. Step through the process.
5. **Causal vs Bidirectional** — Toggle between GPT-style (can only look left) and BERT-style (can look everywhere). Visually shows the attention mask as a triangle. Explain why GPT needs the mask for generation.
6. **Build Attention** — Step-by-step walkthrough: raw scores → scale → mask → softmax → weighted sum. Students click through each step and see the numbers transform. Use a short 4-word sentence to keep it manageable.

---

### Module 6: `loss-function-zoo.html` — Loss Function Zoo
**Concept:** Build intuition for how AI measures "wrongness"

**Sections/tabs:**
1. **What is Loss?** — Analogy: A teacher grading homework. The "loss" is how far off the student's answer is. The AI's goal is to get its "grade" (loss) as low as possible.
2. **MSE (Mean Squared Error)** — Interactive: A target value and a prediction slider. As student moves the prediction, show the squared error as a visual area (square drawn on a number line). Show the loss curve (parabola). Explain: "big mistakes are punished WAY more than small ones because we square the error."
3. **Cross-Entropy** — Interactive: A probability slider for "how confident is the model?" Show loss for correct prediction. Key insight: being wrong AND confident is severely punished. Use a "weather forecaster" analogy (predicting 99% sunny when it rains is much worse than predicting 60% sunny).
4. **Compare Side by Side** — Same scenario, different loss functions. Which one punishes overconfidence more? Which one is more forgiving of small errors?
5. **Why It Matters** — Show that the choice of loss function shapes what the model learns. Classification vs regression. Connect back to microGPT: "it uses cross-entropy because it's predicting probabilities of the next character."

---

### Module 7: `bias-detective.html` — Data Bias Detective
**Concept:** Discover how biased training data leads to biased AI

**Sections/tabs:**
1. **The Setup** — Analogy: If you only ever ate pizza from one restaurant, you'd think ALL pizza tastes like that. AI models "think" the training data IS the world.
2. **Name Bias** — Show a training dataset of names. Students can see the distribution (mostly English names). Hit "Generate" — the model produces names that reflect the training data's biases. Toggle to a more diverse dataset — outputs change.
3. **Image Classification** — Simplified scenario: an AI trained to recognize "professional" photos. Show which photos it flags as professional vs unprofessional. Students examine the training data to find the bias (e.g., mostly indoor office settings, certain clothing styles).
4. **Representation Matters** — Interactive bar charts showing dataset composition. Students can add/remove data points from different categories and see how model predictions shift.
5. **What Can We Do?** — Practical strategies: audit your data, diversify sources, test for fairness, involve affected communities. Discussion prompts for class.
6. **Your Turn** — Students design a "fair" training dataset for a given task. See how their choices affect outcomes.

---

### Module 8: `perceptron-to-gpt.html` — AI Timeline: From Perceptron to GPT
**Concept:** Interactive history of AI with a working mini-demo at each era

**Sections/tabs:**
1. **1958: The Perceptron** — Interactive single neuron that classifies points as above/below a line. Students drag the line to classify correctly. Then automated training. Explain: this is where it all started.
2. **1986: Backpropagation** — Small 2-layer network. Show signals going forward, then error going backward. Animated flow of gradients. "This breakthrough let networks LEARN."
3. **1998: CNNs (LeNet)** — Simplified convolution demo: show a filter sliding over a grid of pixels, producing a feature map. Students draw a digit on a small canvas, see convolution filters activate.
4. **2013: Word2Vec** — Interactive word embedding space. Show words as points in 2D (reduced from high-D). Drag words around. Show the famous king - man + woman ≈ queen relationship.
5. **2017: Attention Is All You Need** — Attention heatmap (simplified from Module 5). Show the breakthrough: no more processing one word at a time — attend to everything at once.
6. **2020–2026: The GPT Era** — Scale timeline showing parameter counts exploding. Connect to microGPT. End with: "You now understand every building block that got us here."

Each era card shows: year, name, key innovation (1 sentence), a working interactive demo, and "why it mattered."

---

### Module 9: `embeddings-explorer.html` — Embeddings Explorer
**Concept:** How AI represents words/concepts as points in space

**Sections/tabs:**
1. **What are Embeddings?** — Analogy: Imagine every word has a GPS coordinate in "meaning space." Words with similar meanings are close together. "King" and "queen" are near each other; "king" and "pizza" are far apart.
2. **2D Word Map** — Pre-loaded set of ~50 common words plotted in 2D (using t-SNE-reduced real embeddings or carefully hand-placed clusters). Students can hover to see distances. Clusters should be visible: animals, colors, emotions, foods, etc.
3. **Similarity Calculator** — Select two words from dropdowns, see their cosine similarity score with a visual gauge. "dog" and "puppy" = high similarity. "dog" and "algebra" = low.
4. **Word Arithmetic** — The famous analogy demo. king - man + woman = ? Show the vector math visually with arrows on the 2D map. Provide several pre-built examples. Let students try their own from the vocabulary.
5. **How Tokens Become Embeddings** — Connect to Module 1 (tokenizer) and Module 3 (microGPT). Show that the embedding table IS the first thing the model learns. Each token ID → look up a row in a table → that row IS the embedding.
6. **Beyond Words** — Brief exploration: images, audio, code can all be embedded in similar spaces. Show that AI "understands" by placing things in geometric relationships.

---

### Module 10: `training-dashboard.html` — Training Dashboard Simulator
**Concept:** Experience what it's like to train an AI model from the "engineer's seat"

**Sections/tabs:**
1. **Mission Control** — Dashboard with live-updating charts:
   - Loss curve (training + validation)
   - Accuracy over time
   - Learning rate schedule
   - Sample outputs at current quality
2. **Hyperparameter Controls** — Students adjust before/during training:
   - Learning rate (with presets: "too slow", "just right", "too fast", "explosive")
   - Batch size (1, 8, 32, 128) — show trade-off between speed and stability
   - Model size (small/medium/large) — show underfitting vs good fit vs overfitting
3. **Overfitting Demo** — Train too long. Watch training loss keep dropping but validation loss go UP. Visual: model memorizing noise. "Pop quiz" where the model fails on new data it hasn't seen.
4. **Checkpointing** — "Save" button that snapshots the model at current step. "Restore" to go back. Shows why engineers save checkpoints.
5. **The Training Run** — Full simulation: students hit "Start Training" and watch 1000 steps play out with all metrics updating. Speed controls (1x, 5x, 20x). Events pop up: "Learning rate decay kicked in!", "Validation loss plateauing...", "New best model saved!"

---

### Module 11: `prompt-engineering-lab.html` — Prompt Engineering Lab
**Concept:** Hands-on practice writing effective prompts (uses simulated AI responses, no API needed)

**Sections/tabs:**
1. **What is a Prompt?** — The prompt is like giving instructions to a very capable but very literal assistant. Quality of output depends on quality of input.
2. **Basic Techniques** — Interactive: Given a task, students write a prompt. A simulated "AI" gives different quality responses based on prompt quality (rule-based scoring: does it include specificity? examples? format instructions? role?). Techniques covered:
   - Be specific
   - Give examples (few-shot)
   - Assign a role
   - Specify format
   - Chain of thought ("think step by step")
3. **Prompt Battles** — Two prompts side by side for the same task. Students vote on which would produce better results. Reveal the "AI output" for each. Discuss why one worked better.
4. **Common Mistakes** — Interactive quiz: spot the problem in each prompt. Too vague? Contradictory instructions? Missing context?
5. **Build Your Prompt** — Scaffolded prompt builder: students fill in sections (role, task, context, format, examples) and see them assembled into a complete prompt.
6. **Real Applications** — Show how prompt engineering applies to homework help, creative writing, coding, research — with before/after examples.

---

### Module 12: `confusion-matrix-game.html` — Confusion Matrix Game
**Concept:** Understand classification metrics through a hands-on sorting game

**Sections/tabs:**
1. **The Scenario** — You're training an AI to detect spam emails (or sick patients, or defective products — let students choose the scenario). You need to evaluate: is the AI doing a good job?
2. **Sort the Results** — Students see 20 items and must drag them into a 2×2 grid:
   - True Positive (AI said spam, IS spam)
   - False Positive (AI said spam, NOT spam)
   - True Negative (AI said not spam, NOT spam)
   - False Negative (AI said not spam, IS spam)
3. **Meet the Metrics** — As students sort, live-updating metrics:
   - Accuracy (% correct overall)
   - Precision (of the ones AI flagged, how many were right?)
   - Recall (of the real positives, how many did AI catch?)
   - F1 Score (balance between precision and recall)
4. **The Trade-Off** — Interactive slider: move from "aggressive" (flag everything) to "conservative" (flag almost nothing). Watch precision and recall move in opposite directions. Show ROC curve building in real time.
5. **When Mistakes Matter** — Scenarios where false positives vs false negatives have VERY different costs:
   - Medical diagnosis (missing cancer vs unnecessary biopsy)
   - Spam filter (missing spam vs blocking important email)
   - Self-driving car (braking unnecessarily vs not braking when needed)
6. **Challenge Mode** — Given a target metric (e.g., "maximize recall above 90%"), students adjust the AI's threshold to hit the target.

---

### Module 13: `decision-tree-builder.html` — Decision Tree Builder
**Concept:** Build and visualize decision trees — the most interpretable ML model

**Sections/tabs:**
1. **20 Questions** — Start with the game! AI thinks of an animal. Students ask yes/no questions. Visualize the question tree forming as they play. "Congratulations — you just built a decision tree!"
2. **Build a Tree** — Given a small labeled dataset (e.g., "Will this person like the movie?" with features: age, likes action, likes comedy, weekday/weekend), students manually create split rules by choosing which feature to split on at each node.
3. **Entropy / Information Gain** — Visual: a jar of mixed-color marbles. "How mixed up is this jar?" That's entropy. Splitting well = getting purer groups. Show the calculation visually (no formulas needed — just color ratios and a "purity meter").
4. **Auto-Build** — Click "Build Tree" to see the algorithm choose optimal splits. Step through: at each node, it tries every feature and picks the one that reduces "mixedness" most.
5. **Overfitting a Tree** — Let the tree grow until it has one leaf per data point. Show it's 100% on training data but terrible on new data. Then prune. Visual: a bushy tree getting trimmed.
6. **Random Forest** — "What if we grew MANY different trees and let them vote?" Animate 10 trees being built on random subsets, then voting on a new example.

---

### Module 14: `image-convolution-lab.html` — Image Convolution Lab
**Concept:** See how CNNs "see" images through filters/kernels

**Sections/tabs:**
1. **What Computers See** — Show an image → reveal it as a grid of numbers (pixel values). Interactive: hover over pixels to see RGB values. Key insight: to a computer, an image is just a spreadsheet of numbers.
2. **Filters/Kernels** — Interactive: A small grid (3×3) that students can fill with numbers. Slide it across an image and see the output. Pre-loaded filters:
   - Edge detection (horizontal, vertical)
   - Blur / smooth
   - Sharpen
   - Emboss
3. **Apply to Real Images** — Students upload a photo (or choose from provided ones: cat, landscape, text). Apply different filters and see the result in real time.
4. **Stacking Layers** — Show how a CNN stacks: raw pixels → edge detector → shape detector → object detector. Each layer "sees" more complex patterns. Use a visual pyramid going from pixels to edges to textures to objects.
5. **Feature Maps** — Apply a bank of filters to an image and show all the feature maps as a grid of small images. Students can see that different filters "light up" for different features.
6. **The Full CNN** — Animated data flow: image → convolutions → pooling (shrink) → more convolutions → flatten → classify. Connect back to Module 2 (the final layers are just the neural network from the playground).

---

### Module 15: `reinforcement-learning-game.html` — RL Grid World
**Concept:** Learn reinforcement learning by training an agent in a grid world

**Sections/tabs:**
1. **The Idea** — Analogy: Training a dog. No textbook — just rewards and experience. The agent tries things, gets rewards or penalties, and learns a strategy (policy).
2. **Grid World** — A simple grid (6×6) with:
   - Agent (starting position)
   - Goal (positive reward: +10)
   - Traps (negative reward: -5)
   - Walls (can't pass)
   Students manually control the agent first with arrow keys to build intuition.
3. **Q-Table** — Show the Q-table updating in real time as the agent explores. Each cell shows the "value" of each action (up/down/left/right) with color intensity. Students can see values propagate backward from the goal.
4. **Watch It Learn** — Hit "Train" and watch the agent stumble around randomly at first, then gradually find efficient paths. Speed control. Episode counter. Reward chart showing average reward increasing.
5. **Explore vs Exploit** — Interactive slider for epsilon (exploration rate). Too much exploration = never commits. Too little = gets stuck in first path found. Students find the sweet spot.
6. **Design Your World** — Students place walls, goals, and traps on the grid, then train an agent to solve their custom maze. Share challenge: "Can you make a maze the agent takes 500+ episodes to solve?"

---

## Additional Build Notes

### File Naming Convention
All files should be named in kebab-case: `module-name.html`

### Module Index Page
Also build an `index.html` that serves as the home page / launcher for the entire suite. It should:
- Show the course title "AI & Machine Learning Interactive Lab"
- Display all modules as cards in a grid with:
  - Module number and name
  - One-sentence description
  - Difficulty indicator (Beginner / Intermediate / Advanced)
  - Color-coded icon
- Suggested learning paths:
  - **Path 1: "How does AI work?"** → Modules 1, 2, 4, 3, 5, 6 (microGPT → neural nets → gradient descent → architecture → training → generation)
  - **Path 2: "How does AI learn?"** → Modules 10, 6, 4, 2, 5 (training dashboard → loss functions → gradient descent → neural nets → training)
  - **Path 3: "AI and society"** → Modules 7, 12, 11 (bias detective → confusion matrix → prompt engineering)
  - **Path 4: "Computer vision"** → Modules 14, 2, 13 (convolution lab → neural nets → decision trees)
- Works as a standalone file that links to the other modules via relative paths (all in same folder)

### Consistent Footer
Every module should have a small footer: "AI & ML Interactive Lab • Valley Stream Central High School District • Built for learning, not grades 🎓"

### Print Friendliness
Include a `@media print` stylesheet that hides interactive controls and shows a clean summary of the content for students who want to review.

### Suggested Module Difficulty Ratings
| Module | Difficulty | Prerequisites |
|--------|-----------|---------------|
| 1. microGPT Explorer | Intermediate | None |
| 2. Neural Network Playground | Beginner | None |
| 3. Tokenizer Lab | Beginner | None |
| 4. Gradient Descent Mountain | Beginner | None |
| 5. Attention Explorer | Intermediate | Module 1 or 3 |
| 6. Loss Function Zoo | Beginner | None |
| 7. Bias Detective | Beginner | None |
| 8. Perceptron to GPT Timeline | Beginner | None |
| 9. Embeddings Explorer | Intermediate | Module 3 |
| 10. Training Dashboard | Intermediate | Modules 4, 6 |
| 11. Prompt Engineering Lab | Beginner | None |
| 12. Confusion Matrix Game | Beginner | None |
| 13. Decision Tree Builder | Beginner | None |
| 14. Image Convolution Lab | Intermediate | Module 2 |
| 15. RL Grid World | Advanced | Modules 2, 4 |

### Quality Checklist (for each module)
- [ ] Self-contained single HTML file
- [ ] Responsive on mobile (test at 375px width)
- [ ] All interactive elements have clear instructions
- [ ] Analogies come before technical explanations
- [ ] No jargon without definition
- [ ] At least 3 interactive "try it" moments per module
- [ ] Consistent design system (colors, fonts, card styles)
- [ ] Footer present
- [ ] No external dependencies that require sign-in
- [ ] Works offline after initial load (all CDN resources cached)
- [ ] Print stylesheet included

---

## Build Order Suggestion

Build in this order (each builds on patterns from the previous):
1. `index.html` (launcher page)
2. `neural-network-playground.html` (establishes the interactive canvas pattern)
3. `gradient-descent-mountain.html` (reuses canvas pattern, adds 3D)
4. `tokenizer-lab.html` (text-focused, establishes the token display pattern)
5. `microgpt-explorer.html` (combines tokens + training + attention)
6. `attention-explorer.html` (builds on token display + heatmap patterns)
7. `loss-function-zoo.html` (interactive charts)
8. `training-dashboard.html` (combines charts + controls from previous modules)
9. `embeddings-explorer.html` (2D point visualization)
10. `bias-detective.html` (data visualization + ethics)
11. `confusion-matrix-game.html` (drag-and-drop + metrics)
12. `decision-tree-builder.html` (tree visualization)
13. `image-convolution-lab.html` (canvas pixel manipulation)
14. `perceptron-to-gpt.html` (integrates mini-demos from all previous modules)
15. `reinforcement-learning-game.html` (grid game + Q-learning)
16. `prompt-engineering-lab.html` (text-focused, rule-based scoring)
