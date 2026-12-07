# One Smudge, Two Predictions

*Comic 8 · Image robustness*

It’s picture day for a bicycle. The photographer has two jobs: keep the bike still and move one smudge.

![A robot photographer polishes a smudged filter while a red bicycle poses on a country lane.](trustworthy-ai-comic-bicycle.jpg)

<p>“Which side is your good side?” the robot photographer asks.</p>
<p>“The one with both wheels,” says the bicycle.</p>
<p>One portrait later, the robot spots a smudge over a cloud. The bicycle approves. Then the robot slides the very same smudge down over its front wheel.</p>
<blockquote><p>“Hang on,” says the bicycle. “The cloud didn’t need those spokes. I do.”</p></blockquote>
<h2>Place your bet</h2>
<p>Imagine an AI has to label this picture. Which smudge would you bet is more likely to change its answer? Switch between the two and see which clues you lose.</p>
<p><a href="https://cssanchit.github.io/cssanchit/blog/imagenet-lc-localized-image-corruption.html#smudge-demo">Move the smudge in the interactive comic</a>.</p>
<details><summary>See the bicycle’s bet</summary><p>“Front wheel. I’ve spent years growing those spokes.” It’s a reasonable bet. With the sky blurred, both wheels are sharp. With the front wheel blurred, some of its fine detail disappears. The frame and back wheel could still give the bicycle away. To find out what a particular model predicts, we’d have to run it on both versions.</p></details>
<h2>What the smudge tells us</h2>
<p>A test report could describe both pictures exactly the same way: “One small patch of blur.” Yet the two patches hide different evidence. When testing image recognition, ask <strong>where did the damage land?</strong> alongside <strong>how severe was it?</strong></p>
<p>That question motivated our <strong>ImageNet-LC</strong> benchmark. An object detector first locates an object in a photo. We apply changes such as blur inside the detected region and evaluate how well classifiers still recognise the object. That lets us test what happens when the part we care about is the part that gets damaged. <a href="https://doi.org/10.1007/978-3-032-31397-3_26">Read the ImageNet-LC paper</a>.</p>
<p>The robot offers a retake. The bicycle has one request. “Next time, wipe the lens.”</p>

[Browse all eight comics](trustworthy-ai-in-comics.md)
