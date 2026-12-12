# The rock that blinked

*Comic 8 · How AI sees pictures*

A robot goes birdwatching. It counts three rocks. Then one of them blinks.

![A little bird sits on a rock beside a robot looking the other way with binoculars.](trustworthy-ai-comic-bird.jpg)

<blockquote><p>“Did that rock just blink?” asks the robot.</p><p>“Twice,” says the bird.</p></blockquote>
<h2>Can you spot the bird?</h2>
<p>Start with the camouflage photo. Guess where the bird is, then switch to the original. Look at its head and back. What helped you see it?</p>

![The edited bird photo with camouflage](imagenet-lc-bird-camouflage.png)

<details><summary>Show the original photo</summary><p><img src="imagenet-lc-bird-original.png" alt="A small bird stands on a rock. Its pale head and dark wing stand out."></p></details>

[Switch between both photos](https://cssanchit.github.io/cssanchit/blog/imagenet-lc-localized-image-corruption.html#spot-the-bird).

<h2>Would an AI still call it a bird?</h2>
<p>In the original photo, the bird stands out against the water and rock. In the edited photo, its colours and markings blend into the scene. <strong>The bird is in the same place. The clues that help you see it are harder to find.</strong></p>
<p>That’s one test in <strong>ImageNet-LC</strong>. First, a tool draws a box around the bird in the original photo. We add camouflage inside that box and leave the rest of the photo alone. Then we ask an AI to name what’s in each picture. Can it still get the bird right?</p>
<p>We tried this with many photos and 12 AI models. A model called <strong>DeiT</strong> made the fewest mistakes on the camouflage test.</p>
<p>Remember Daisy the cow? In her portraits we changed the scenery and kept the animal fixed. Here we kept the scenery outside the box fixed and changed the clues inside it. If a model gets both pictures wrong, can we blame the camouflage?</p>
<details><summary>Check the original first</summary><p>Only a correct answer on the original followed by a wrong answer on the edited photo shows a new mistake on this pair. Count those changes across many pairs to see how often the model loses a correct answer.</p></details>

<p>The robot makes a note for its next trip. “Count the rocks. Wait for a blink. Count again.”</p>
<p>These two photos come from the ImageNet-LC paper. <a href="https://doi.org/10.1007/978-3-032-31397-3_26">Read the paper</a> · <a href="https://www.kaggle.com/datasets/sanchitgupta10/imagenet-pc">Explore the dataset</a>.</p>

[Browse all eight comics](trustworthy-ai-in-comics.md)
