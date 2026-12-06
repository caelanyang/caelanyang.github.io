---
layout: single
title: "Moments"
permalink: /moments/
author_profile: true
toc: false
classes: wide moments-page
---

<link rel="stylesheet" href="{{ '/assets/css/moments.css' | relative_url }}">

<div class="moments-container">
  <div class="moments-header">
    <p>爱好文艺，趣味高雅，精通各种雕虫小技</p>
  </div>
  
  <div class="moments-timeline">
    {% assign sorted_moments = site.moments | sort: 'date' | reverse %}
    {% for moment in sorted_moments %}
    <div class="moment-item" data-date="{{ moment.date | date: '%Y-%m-%d' }}">
      <div class="moment-date-column">
        <div class="moment-date">{{ moment.date | date: "%b %-d" }}</div>
        <div class="moment-year">{{ moment.date | date: "%Y" }}</div>
      </div>
      
      <div class="moment-entry">
        <div class="moment-avatar">
          <img src="{{ '/assets/images/avatar-moments.jpg' | relative_url }}" alt="Jiacheng">
        </div>
        
        <div class="moment-content">
          <div class="moment-header">
            <span class="moment-author">Jiacheng</span>
            {% if moment.tags %}
            {% assign valid_tags = "" | split: "," %}
            {% for tag in moment.tags %}
              {% if tag and tag != "" and tag != " " %}
                {% assign valid_tags = valid_tags | push: tag %}
              {% endif %}
            {% endfor %}
            
            {% if valid_tags.size > 0 %}
            <div class="moment-tags">
              {% for tag in valid_tags %}
              <span class="moment-tag">#{{ tag }}</span>
              {% endfor %}
            </div>
            {% endif %}
            {% endif %}
          </div>
          
          {% if moment.content and moment.content != empty %}
          <div class="moment-text">
            {{ moment.content | markdownify }}
          </div>
          {% endif %}
          
          {% if moment.pictures %}
          {% assign valid_pictures = "" | split: "," %}
          {% for image in moment.pictures %}
            {% if image and image != "" and image != " " %}
              {% assign valid_pictures = valid_pictures | push: image %}
            {% endif %}
          {% endfor %}
          
          {% if valid_pictures.size > 0 %}
          <div class="moment-images {% if valid_pictures.size == 1 %}single-image{% elsif valid_pictures.size <= 3 %}few-images{% else %}many-images{% endif %}">
            {% for image in valid_pictures %}
            <button type="button" class="moment-image" data-index="{{ forloop.index0 }}" data-src="{{ image | relative_url }}" aria-label="查看第 {{ forloop.index }} 张图片">
              <img src="{{ image | relative_url }}" alt="Moment image" loading="lazy">
            </button>
            {% endfor %}
          </div>
          {% endif %}
          {% endif %}
          
          {% if moment.link %}
          <div class="moment-link">
            <a href="{{ moment.link.url }}" target="_blank" rel="noopener">
              <div class="link-preview">
                {% if moment.link.image %}
                <img src="{{ moment.link.image }}" alt="Link preview">
                {% endif %}
                <div class="link-info">
                  <h4>{{ moment.link.title }}</h4>
                  {% if moment.link.description %}
                  <p>{{ moment.link.description }}</p>
                  {% endif %}
                </div>
              </div>
            </a>
          </div>
          {% endif %}
          
          <div class="moment-time">{{ moment.date | date: "%H:%M" }}{% if moment.note and moment.note != empty %} {{ moment.note }}{% endif %}</div>
        </div>
      </div>
    </div>
    {% endfor %}
    
    {% if site.moments.size == 0 %}
    <div class="no-moments">
      <p>还没有任何 moments，开始记录你的生活吧！</p>
    </div>
    {% endif %}
  </div>
</div>

<!-- Image Modal (native <dialog> with light-dismiss & top-layer transitions) -->
<dialog id="imageModal" class="image-modal" closedby="any" aria-label="图片预览">
  <div class="modal-stage">
    <button type="button" id="closeModalBtn" class="modal-close" aria-label="关闭预览" autofocus>&times;</button>
    <img class="modal-content" id="modalImage" alt="Moments 图片预览">
    <div class="modal-nav">
      <button type="button" id="prevBtn" aria-label="上一张">‹</button>
      <button type="button" id="nextBtn" aria-label="下一张">›</button>
    </div>
  </div>
  <div class="modal-counter" aria-live="polite">
    <span id="imageCounter"></span>
  </div>
</dialog>

<script>
(function() {
  var currentImageIndex = 0;
  var currentImages = [];
  var supportsDisplayTransition;

  function canTransitionDisplay() {
    if (supportsDisplayTransition !== undefined) return supportsDisplayTransition;
    if (!window.CSS || !CSS.supports || !CSS.supports('transition-behavior', 'allow-discrete') || !document.body) {
      return false;
    }
    var probe = document.createElement('div');
    probe.style.cssText = 'transition: display 1s allow-discrete !important; display: block;';
    document.body.appendChild(probe);
    getComputedStyle(probe).display;
    probe.style.display = 'none';
    supportsDisplayTransition = getComputedStyle(probe).display === 'block';
    probe.remove();
    return supportsDisplayTransition;
  }

  function supportsTopLayerExit() {
    return Boolean(window.CSS && CSS.supports && CSS.supports('overlay', 'auto') && canTransitionDisplay());
  }

  function closeTopLayer(dialog) {
    if (!dialog || !dialog.open) return;
    if (supportsTopLayerExit()) {
      dialog.close();
      return;
    }
    if (dialog.hasAttribute('data-closing')) return;
    dialog.setAttribute('data-closing', '');
    var animations = typeof dialog.getAnimations === 'function'
      ? dialog.getAnimations({ subtree: true })
      : [];
    if (animations.length === 0) {
      dialog.removeAttribute('data-closing');
      dialog.close();
      return;
    }
    Promise.race([
      Promise.allSettled(animations.map(function(a) { return a.finished; })),
      new Promise(function(resolve) { setTimeout(resolve, 600); })
    ]).then(function() {
      if (!dialog.hasAttribute('data-closing')) return;
      dialog.removeAttribute('data-closing');
      if (dialog.open) dialog.close();
    });
  }

  document.addEventListener('DOMContentLoaded', function() {
    var modal = document.getElementById('imageModal');
    var modalImg = document.getElementById('modalImage');
    var counter = document.getElementById('imageCounter');
    var closeBtn = document.getElementById('closeModalBtn');
    var prevBtn = document.getElementById('prevBtn');
    var nextBtn = document.getElementById('nextBtn');

    if (!modal || !modalImg) return;

    function updateImageCounter() {
      counter.textContent = (currentImageIndex + 1) + ' / ' + currentImages.length;
      modalImg.alt = 'Moments 图片预览 (' + (currentImageIndex + 1) + ' / ' + currentImages.length + ')';
    }

    function updateNavButtons() {
      var hideNav = currentImages.length <= 1;
      prevBtn.hidden = hideNav;
      nextBtn.hidden = hideNav;
    }

    function openImageModal(imageSrc, index, images) {
      currentImageIndex = parseInt(index, 10) || 0;
      currentImages = images;
      modal.removeAttribute('data-closing');
      modalImg.src = imageSrc;
      updateImageCounter();
      updateNavButtons();
      if (!modal.open) {
        modal.showModal();
      }
    }

    function changeImage(direction) {
      if (currentImages.length <= 1) return;
      currentImageIndex = (currentImageIndex + direction + currentImages.length) % currentImages.length;
      modalImg.src = currentImages[currentImageIndex];
      updateImageCounter();
    }

    document.querySelectorAll('.moment-image').forEach(function(imageBtn) {
      imageBtn.addEventListener('click', function() {
        var imageSrc = this.getAttribute('data-src');
        var index = this.getAttribute('data-index');
        var imagesContainer = this.closest('.moment-images');
        var images = Array.from(imagesContainer.querySelectorAll('.moment-image')).map(function(btn) {
          return btn.getAttribute('data-src');
        });
        openImageModal(imageSrc, index, images);
      });
    });

    closeBtn.addEventListener('click', function() {
      closeTopLayer(modal);
    });

    prevBtn.addEventListener('click', function() {
      changeImage(-1);
    });

    nextBtn.addEventListener('click', function() {
      changeImage(1);
    });

    // Animate exit on native cancel (Esc / closedby light dismiss) when top-layer exit fallback is needed
    modal.addEventListener('cancel', function(event) {
      if (!supportsTopLayerExit()) {
        event.preventDefault();
        closeTopLayer(modal);
      }
    });

    // Fallback for browsers without <dialog closedby="any"> support (e.g. Safari)
    if (!('closedBy' in HTMLDialogElement.prototype)) {
      var isOutside = function(e) {
        var rect = modal.getBoundingClientRect();
        return (
          e.clientX < rect.left ||
          e.clientX > rect.right ||
          e.clientY < rect.top ||
          e.clientY > rect.bottom
        );
      };
      var pressedOutside = false;
      modal.addEventListener('pointerdown', function(e) {
        pressedOutside = e.target === modal && isOutside(e);
      });
      modal.addEventListener('pointerup', function(e) {
        if (pressedOutside && e.target === modal && isOutside(e)) {
          closeTopLayer(modal);
        }
        pressedOutside = false;
      });
    }

    // Keyboard image navigation while dialog is open (Escape is handled natively by <dialog>)
    modal.addEventListener('keydown', function(event) {
      if (event.key === 'ArrowLeft') {
        event.preventDefault();
        changeImage(-1);
      } else if (event.key === 'ArrowRight') {
        event.preventDefault();
        changeImage(1);
      }
    });
  });
})();
</script>