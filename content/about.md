+++
title = 'About'
layout = 'single'
ShowToc = false
hideMeta = true
+++

## C6r1t3's here!

![C6r1t3 avatar](/images/h4ck.jpg)

<p class="about-intro">I am a second-year Cybersecurity student at KMA (Academy of Cryptography Techniques).</p>

Find me there:

{{< social-links >}}

<section class="pgp-key-card" aria-labelledby="pgp-key-title">
  <p class="pgp-key-label" id="pgp-key-title">PGP PUBLIC KEY FINGERPRINT</p>
  <code class="pgp-key-fingerprint">712F A352 ACEB BC40 6C2D F110 734F C1CA 28D3 EA63</code>
  <p class="pgp-key-id">Key ID: <code>734FC1CA28D3EA63</code></p>
  <div class="pgp-key-actions">
    <button class="pgp-copy-button" id="pgp-copy-button" type="button" aria-live="polite">Click to copy key ID</button>
    <a class="pgp-download-link" href="/pgp-key.asc" download>[Download .asc]</a>
  </div>
</section>

<script>
(() => {
  const button = document.getElementById('pgp-copy-button');
  if (!button) return;

  const fingerprint = '712F A352 ACEB BC40 6C2D F110 734F C1CA 28D3 EA63';
  const defaultLabel = 'Click to copy key ID';
  let resetTimer;

  button.addEventListener('click', async () => {
    window.clearTimeout(resetTimer);
    try {
      await navigator.clipboard.writeText(fingerprint);
      button.textContent = 'PGP FINGERPRINT COPIED!';
      button.classList.add('is-copied');
    } catch (error) {
      console.error('Unable to copy PGP fingerprint to clipboard.', error);
      button.textContent = 'COPY FAILED - TRY AGAIN';
      button.classList.remove('is-copied');
    }

    resetTimer = window.setTimeout(() => {
      button.textContent = defaultLabel;
      button.classList.remove('is-copied');
    }, 2500);
  });
})();
</script>
