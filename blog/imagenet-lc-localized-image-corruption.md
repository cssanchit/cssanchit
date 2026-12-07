# One Smudge, Two Predictions

*Comic 8 · How AI sees pictures*

One bike. One blurry spot. Move it from the sky to the front wheel. Would an AI still see a bike?

![A robot cleans its camera while a red bike waits for its photo.](trustworthy-ai-comic-bicycle.jpg)

<p>“Which side is your good side?” asks the robot with the camera.</p>
<p>“The one with both wheels,” says the bike.</p>
<p>The robot takes a photo. There’s a blurry spot over a cloud. The bike likes the photo just fine. Then the robot moves the spot over the front wheel.</p>
<blockquote><p>“Hey!” says the bike. “I was using that wheel.”</p></blockquote>
<h2>Where would you put the blur?</h2>
<p>Imagine an AI trying to name what’s in the picture. Which spot would make its job harder? Try both.</p>
<p><a href="https://cssanchit.github.io/cssanchit/blog/imagenet-lc-localized-image-corruption.html#smudge-demo">Try both spots in the comic</a>.</p>
<details><summary>See what the bike thinks</summary><p>“Blur the cloud, please.” With the cloud blurred, you can still see every spoke. Blur the wheel and the spokes get fuzzy. The AI might still spot the bike from its frame or back wheel. We’d have to test it on both pictures to know.</p></details>
<p><strong>The blur is the same size in both pictures. What it hides can change the AI’s answer.</strong></p>
<h2>How we test this</h2>
<p>We built a test called <strong>ImageNet-LC</strong>. First, a tool finds an object in a photo. Then we change part of the picture where the object is, for example by adding blur. We check whether an AI can still name the object. <a href="https://doi.org/10.1007/978-3-032-31397-3_26">Read our paper</a>.</p>
<p>“One more photo?” asks the robot. “Sure,” says the bike. “Wipe the lens first.”</p>

[Browse all eight comics](trustworthy-ai-in-comics.md)
