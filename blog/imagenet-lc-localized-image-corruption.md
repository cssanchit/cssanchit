# The rock that blinked

*Tinku, Piku & Their Robots · 8 of 8 · ImageNet-LC · Visual robustness*

One last outing before sunset. Three rocks, two robots and a very patient bird.

[Read panel by panel](https://cssanchit.github.io/cssanchit/blog/imagenet-lc-localized-image-corruption.html)

![The siblings watch GappuBot scan the lakeshore with binoculars.](art/bird.webp)

**Panel 1** · The siblings watch GappuBot scan the lakeshore with binoculars.

- **GappuBot** Three rocks. Zero birds.
- **Tinku** Didi, the middle rock just blinked.

**Panel 2** · A grey bird blends into a grey rock by the water.

- **Piku** Are you sure?
- **Tinku** I was. Then I blinked.

**Panel 3** · Piku and Tinku compare two pictures of a bird with Tarku.

- **Tarku 2.0** I made the bird blend in. Same shore. Same spot.
- **Piku** Remember Daisy? That time we changed the scenery.

**Panel 4** · A little bird lands on GappuBot’s binoculars as the siblings laugh.

- **GappuBot** Still no birds.
- **Tinku** Any changes at all?
- **GappuBot** The binoculars are heavier.

<h2>Can you find the bird?</h2>
<p>Pick a spot in the camouflage photo. Switch to the original, then switch back. Which clue can you see now that you missed the first time?</p>

![The edited bird photo with camouflage](imagenet-lc-bird-camouflage.png)

<details><summary>Show the original photo</summary><p><img src="imagenet-lc-bird-original.png" alt="A small bird stands on a rock. Its pale head and dark wing stand out."></p></details>

[Switch between both photos](https://cssanchit.github.io/cssanchit/blog/imagenet-lc-localized-image-corruption.html#spot-the-bird).


<p>In <strong>ImageNet-LC</strong>, a tool draws a box around the bird. We add camouflage inside that box. The rest of the picture stays fixed. In <a href="shortcut-learning-spurious-correlation.md">Daisy’s portraits</a>, the scenery changed while the cow stayed the same. Together the two tests help us ask which visual clues a model depends on.</p>
<p>These images come from our study of 12 models. DeiT made the fewest mistakes on the camouflage test. One pair lets you see the effect for yourself. To measure it, we need many pairs.</p>
<details>
<summary>If the model gets both photos wrong, did camouflage cause a new mistake?</summary>
<p>No. Count cases where a correct identification becomes wrong after the edit. Start with the photos the model got right, report how many there were, and check how often it lost the correct answer. Then try a different change to see whether the pattern holds.</p>
</details>
<p class="sources"><a href="https://doi.org/10.1007/978-3-032-31397-3_26">Read the ImageNet-LC paper</a> · <a href="https://www.kaggle.com/datasets/sanchitgupta10/imagenet-pc">Explore the dataset</a></p>
<aside class="coda">
<p class="tag">Back by the lake</p>
<p>“I wish I could see that bird up close,” says Tinku.</p>
<p>GappuBot reaches for his tape measure. Piku holds her breath.</p>
<p>He puts it away. “Would you like to borrow my binoculars?”</p>
</aside>

---

[Start again · The genie who took a wish literally](alignment-in-ai-agents.md) · [All stories](trustworthy-ai-in-comics.md)
