---
filename: captions.html
preview: Why I don't caption my photography.
published: 2026-12-11
started: 2026-07-08
type: post
---

# Don't Describe Your Art

I took a wine tasting class once.
Partway through, the instructor asked us to write down flavor notes of each wine.
"No wrong answers, just write what you feel!"

Confidently writing down notes like _sunset_ and _winter_ and _Christmas_,
I later felt embarrassed when the instructor listed the actual notes and congratulated the people who "got them right".

I'll never forget that feeling.
Of deflatement.
That for a moment, I'd hatched my own interpretation from nothing.
Then it was swiped away by an expert and purported naïve.

## Photography

I'm a photographer, and it helps me to study others' photographs.
So far I've found only two types of photos in this world.
There's the type that gives me that feeling back,
and the type that swipes it away.

The difference isn't the composition or colors or angle or subject.
It's simply whether or not the artist has described the photograph.
A title or caption or piece of commentary brings me right back to that wine tasting class, the one where I got it wrong.

## Examples

I've hidden captions below to allow you to interpret the photos for yourself.
Once you have, reveal the caption.

<style>
  .caption-example {
    margin: 2rem 0 4rem;
  }

  .caption-example > .thumbnail {
    aspect-ratio: 3 / 2;
  }

  .caption-reveal summary {
    cursor: pointer;
  }

  .caption-reveal summary[aria-disabled="true"] {
    cursor: wait;
  }

  .caption-reveal p {
    margin: 0.75rem 0 0;
  }
</style>

<figure class="gallery-item caption-example" data-gallery-photo="/img/captions-god.jpg">
  <input type="checkbox" aria-label="View photo full screen" />
  <img
    alt="Person looks upward between vertical blue and pink light strips in a neon-lit room."
    class="thumbnail"
    src="/img/captions-god.jpg"
  />
  <figcaption class="caption exif">
    <details class="caption-reveal">
      <summary>&lt;click to reveal&gt;</summary>
      <p><em>Does God Exist? #god #religion #christianity #jesusismysavior #deepphotos</em></p>
    </details>
  </figcaption>
</figure>

<figure class="gallery-item caption-example" data-gallery-photo="/img/captions-cats.JPG">
  <input type="checkbox" aria-label="View photo full screen" />
  <img
    alt="Two terracotta cat figures and two miniature houses sit on a dark shelf among leafy shrubs."
    class="thumbnail"
    src="/img/captions-cats.JPG"
  />
  <figcaption class="caption exif">
    <details class="caption-reveal">
      <summary>&lt;click to reveal&gt;</summary>
      <p><em>I thought it was cute that the cats and the houses were the same
      size! How do they fit in there??</em></p>
    </details>
  </figcaption>
</figure>

<figure class="gallery-item caption-example" data-gallery-photo="/img/captions-doll.JPG">
  <input type="checkbox" aria-label="View photo full screen" />
  <img
    alt="Weathered wooden display holds Japanese calligraphy, a neighborhood map, and a partially missing English sign."
    class="thumbnail"
    src="/img/captions-doll.JPG"
  />
  <figcaption class="caption exif">
    <details class="caption-reveal">
      <summary>&lt;click to reveal&gt;</summary>
      <p><em>They should really take better care of their signage, I nearly got
      lost.</em></p>
    </details>
  </figcaption>
</figure>

<script>
  document.querySelectorAll(".caption-reveal").forEach((details) => {
    const item = details.closest(".gallery-item");
    const input = item.querySelector("input[type=checkbox]");
    const summary = details.querySelector("summary");
    let timer;
    let ready = false;

    const reset = () => {
      window.clearTimeout(timer);
      timer = undefined;
      ready = false;
      details.open = false;
      summary.setAttribute("aria-disabled", "true");
      summary.textContent = "<text can be revealed after 5 seconds>";
    };

    const sync = () => {
      if (!input.checked || !item.classList.contains("is-active")) {
        reset();
        return;
      }
      if (ready || timer) return;

      timer = window.setTimeout(() => {
        ready = true;
        timer = undefined;
        summary.removeAttribute("aria-disabled");
        summary.textContent = "<click to reveal>";
      }, 5000);
    };

    details.addEventListener("click", (event) => {
      event.stopPropagation();
      if (!ready) event.preventDefault();
    });
    new MutationObserver(sync).observe(item, {
      attributes: true,
      attributeFilter: ["class"],
    });
    reset();
  });
</script>

Did I sufficiently ruin the photos for you?
If you're like me,
the photos had some mystery and sparked some imagination.
Then the author ruined it.^[The captions are fake. The photos are my own.]

I've seen exceptions,
like a title that participates in the art by misdirection or mystery.
But in my opinion 99% of the time they detract from it.

(I'm not including alt text in my critique here, which is purely assistive.)

## What If You Need To Title Them?

I recently created a store for my own photos and,
needing to put _something_ in the title field,
chose to name them by year and order: `2026-A` `2026-B`, etc.

In a way this is what wine does on its own.
Wine labels may have more pizazz than an alphanumeric ID, but they don't 
say much about the flavor beyond a broad category.

Be like the wine, not the wine class.
[Leave something out.](localhost:8100/english.html#exclude)
Let the viewer handle the
interpretive last mile! Let them bring their life experiences to the table and
relate with the art in a way that works for them.
