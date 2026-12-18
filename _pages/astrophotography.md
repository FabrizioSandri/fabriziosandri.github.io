---
layout: page
title: Astrophotography
permalink: /astrophotography/
description: A gallery of my night-sky photography.
nav: true
nav_order: 4
---

<style>
  .astro-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
    gap: 1rem;
  }

  @media (max-width: 560px) {
    .astro-grid { grid-template-columns: 1fr; }
  }

  .astro-item {
    min-width: 0;
  }

  .astro-card {
    border-radius: 6px;
    overflow: hidden;
    cursor: pointer;
    background: var(--global-bg-secondary, #f5f5f5);
    border: 1px solid var(--global-divider-color, #e0e0e0);
    transition: box-shadow 0.2s ease, transform 0.2s ease;
  }

  .astro-card:hover {
    transform: translateY(-2px);
    box-shadow: 0 4px 16px rgba(0,0,0,0.15);
  }

  .astro-card:focus-visible {
    outline: 2px solid var(--global-theme-color, #333);
    outline-offset: 2px;
  }

  .astro-card-img-wrap {
    overflow: hidden;
  }

  .astro-card-img-wrap img,
  .astro-card-img-wrap .img-fluid {
    display: block;
    width: 100%;
    height: auto;
    transition: transform 0.3s ease;
  }

  .astro-card:hover .astro-card-img-wrap img,
  .astro-card:hover .astro-card-img-wrap .img-fluid {
    transform: scale(1.03);
  }

  .astro-card-info {
    padding: 0.6rem 0.75rem 0.75rem;
  }

  .astro-card-title {
    font-size: 0.875rem;
    font-weight: 600;
    margin-bottom: 0.4rem;
    line-height: 1.3;
  }

  .astro-card-meta {
    display: flex;
    flex-wrap: wrap;
    gap: 0.3rem;
  }

  /* Badges */
  .astro-badge {
    font-size: 0.7rem;
    font-weight: 500;
    padding: 2px 8px;
    border-radius: 9999px;
    line-height: 1.5;
  }

  .astro-badge-scope {
    background: rgba(100, 160, 230, 0.12);
    color: #5a9fd4;
    border: 1px solid rgba(100, 160, 230, 0.25);
  }

  .astro-badge-frames {
    background: var(--global-bg-secondary, rgba(0,0,0,0.05));
    color: var(--global-text-color-light, #888);
    border: 1px solid var(--global-divider-color, #ddd);
  }

  .astro-badge-time {
    background: rgba(200, 160, 60, 0.1);
    color: #b8882a;
    border: 1px solid rgba(200, 160, 60, 0.2);
  }

  /* Lightbox */
  .astro-modal {
    display: none;
    position: fixed;
    inset: 0;
    z-index: 9999;
    background: rgba(0,0,0,0.85);
    align-items: center;
    justify-content: center;
    padding: 1rem;
  }

  .astro-modal.active {
    display: flex;
  }

  .astro-modal-inner {
    position: relative;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.75rem;
    max-width: min(92vw, 1100px);
  }

  .astro-modal-inner img {
    display: block;
    max-width: 100%;
    max-height: 85vh;
    border-radius: 6px;
  }

  .astro-modal-caption {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: center;
    gap: 0.4rem;
  }

  .astro-modal-title {
    font-size: 0.85rem;
    font-weight: 600;
    color: #eee;
    margin-right: 0.25rem;
  }

  .astro-modal-close {
    position: absolute;
    top: -0.75rem;
    right: -0.5rem;
    width: 32px;
    height: 32px;
    border-radius: 50%;
    background: rgba(255,255,255,0.1);
    border: 1px solid rgba(255,255,255,0.2);
    color: #fff;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    font-size: 18px;
    line-height: 1;
    transition: background 0.15s;
  }

  .astro-modal-close:hover {
    background: rgba(255,255,255,0.2);
  }

  .astro-empty {
    text-align: center;
    color: var(--global-text-color-light, #888);
    padding: 3rem 0;
    font-size: 0.9rem;
  }
</style>

{% assign astrophotography_images = site.static_files | where_exp: "file", "file.path contains '/assets/img/astrophotography/'" | sort: "name" | reverse %}
{% assign shown_count = 0 %}

<div class="astro-grid" id="astro-gallery">
  {% for image in astrophotography_images %}
    {% assign ext = image.extname | downcase %}
    {% if ext == '.jpg' or ext == '.jpeg' or ext == '.png' or ext == '.webp' or ext == '.gif' or ext == '.tiff' %}
      {% assign shown_count = shown_count | plus: 1 %}
      {% assign photo = site.data.astrophotography | where: "file", image.name | first %}
      {% assign telescope = photo.telescope | default: "Seestar S50" %}
      {% assign frames = photo.frames | default: 0 %}
      {% assign exposure_seconds = photo.exposure_seconds | default: 0 %}
      {% assign total_seconds = frames | times: exposure_seconds %}
      {% assign total_hours_img = total_seconds | divided_by: 3600.0 %}
      {% assign subject = photo.subject | default: image.name %}

      <div class="astro-item"{% if photo.order != nil %} data-order="{{ photo.order }}"{% endif %}>
        <div
          class="astro-card"
          role="button"
          tabindex="0"
          aria-label="View {{ subject }} full size"
          data-src="{{ image.path | relative_url }}"
          data-title="{{ subject }}"
          data-telescope="{{ telescope }}"
          data-frames="{{ frames }}"
          data-exposure="{{ exposure_seconds }}"
          data-hours="{{ total_hours_img | round: 1 }}"
        >
          <div class="astro-card-img-wrap">
            {% include figure.liquid path=image.path alt=subject title=subject class="img-fluid" loading="lazy" %}
          </div>
          <div class="astro-card-info">
            <div class="astro-card-title">{{ subject }}</div>
            <div class="astro-card-meta">
              <span class="astro-badge astro-badge-scope">{{ telescope }}</span>
              {% if frames > 0 %}
              <span class="astro-badge astro-badge-frames">{{ frames }}&times;{{ exposure_seconds }}s</span>
              {% endif %}
              {% if total_hours_img > 0 %}
              <span class="astro-badge astro-badge-time">{{ total_hours_img | round: 1 }}h</span>
              {% endif %}
            </div>
          </div>
        </div>
      </div>
    {% endif %}
  {% endfor %}
</div>

{% if shown_count == 0 %}
<div class="astro-empty">
  <p>No photos yet. Add images to <code>assets/img/astrophotography/</code>.</p>
</div>
{% endif %}

<!-- Lightbox -->
<div class="astro-modal" id="astro-modal" role="dialog" aria-modal="true" aria-label="Image lightbox">
  <div class="astro-modal-inner">
    <button class="astro-modal-close" id="astro-modal-close" aria-label="Close">&times;</button>
    <img id="astro-modal-img" src="" alt="">
    <div class="astro-modal-caption">
      <span class="astro-modal-title" id="astro-modal-title"></span>
      <span class="astro-badge astro-badge-scope" id="astro-modal-scope"></span>
      <span class="astro-badge astro-badge-frames" id="astro-modal-frames"></span>
      <span class="astro-badge astro-badge-time" id="astro-modal-time"></span>
    </div>
  </div>
</div>

<script>
(function () {
  const gallery    = document.getElementById('astro-gallery');
  const modal      = document.getElementById('astro-modal');
  const img        = document.getElementById('astro-modal-img');
  const closeBtn   = document.getElementById('astro-modal-close');
  const titleEl    = document.getElementById('astro-modal-title');
  const scopeEl    = document.getElementById('astro-modal-scope');
  const framesEl   = document.getElementById('astro-modal-frames');
  const timeEl     = document.getElementById('astro-modal-time');

  Array.from(gallery.children)
    .sort((a, b) => {
      const aOrder = a.hasAttribute('data-order') ? Number(a.dataset.order) : Infinity;
      const bOrder = b.hasAttribute('data-order') ? Number(b.dataset.order) : Infinity;
      return aOrder - bOrder;
    })
    .forEach(item => gallery.appendChild(item));

  function openModal(card) {
    const d = card.dataset;
    img.src = d.src;
    img.alt = d.title;
    titleEl.textContent  = d.title;
    scopeEl.textContent  = d.telescope;
    scopeEl.style.display  = d.telescope ? '' : 'none';
    framesEl.textContent   = d.frames > 0 ? `${d.frames}×${d.exposure}s` : '';
    framesEl.style.display = d.frames > 0 ? '' : 'none';
    timeEl.textContent     = d.hours > 0 ? `${d.hours}h` : '';
    timeEl.style.display   = d.hours > 0 ? '' : 'none';
    modal.classList.add('active');
    document.body.style.overflow = 'hidden';
    closeBtn.focus();
  }

  function closeModal() {
    modal.classList.remove('active');
    document.body.style.overflow = '';
  }

  gallery.addEventListener('click', e => {
    const card = e.target.closest('.astro-card');
    if (card) openModal(card);
  });

  gallery.addEventListener('keydown', e => {
    if (e.key === 'Enter' || e.key === ' ') {
      const card = e.target.closest('.astro-card');
      if (card) { e.preventDefault(); openModal(card); }
    }
  });

  modal.addEventListener('click', e => { if (e.target === modal) closeModal(); });
  closeBtn.addEventListener('click', closeModal);
  document.addEventListener('keydown', e => {
    if (e.key === 'Escape' && modal.classList.contains('active')) closeModal();
  });
})();
</script>