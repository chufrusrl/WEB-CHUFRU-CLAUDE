# Tracking GA4 + Meta Pixel

## GA4 (gtag.js)

Insertar en el `<head>` global de Tienda Nube:

```html
<!-- GA4 -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXX', {
    send_page_view: true,
    currency: 'ARS'
  });
</script>
```

### Eventos ecommerce minorista

Agregar al final del body o en archivo JS global:

```html
<script>
  document.addEventListener('DOMContentLoaded', function () {
    var addToCartButtons = document.querySelectorAll('[data-action="add-to-cart"], .js-add-to-cart');
    addToCartButtons.forEach(function (button) {
      button.addEventListener('click', function () {
        var productName = button.getAttribute('data-product-title') || document.querySelector('h1').textContent;
        var productPrice = button.getAttribute('data-product-price') || window.chufruProductPrice || 0;

        gtag('event', 'add_to_cart', {
          currency: 'ARS',
          value: Number(productPrice),
          items: [{
            item_name: productName,
            item_category: 'Camisetas',
            quantity: 1
          }]
        });
      });
    });

    var checkoutButton = document.querySelector('.js-checkout-button');
    if (checkoutButton) {
      checkoutButton.addEventListener('click', function () {
        gtag('event', 'begin_checkout', {
          currency: 'ARS'
        });
      });
    }

    document.addEventListener('purchaseCompleted', function (event) {
      var detail = event.detail || {};
      gtag('event', 'purchase', {
        transaction_id: detail.orderId || Date.now().toString(),
        currency: 'ARS',
        value: detail.total || 0,
        items: detail.items || []
      });
    });
  });
</script>
```

## Meta Pixel

Insertar en `<head>`:

```html
<!-- Meta Pixel -->
<script>
  !function(f,b,e,v,n,t,s)
  {if(f.fbq)return;n=f.fbq=function(){n.callMethod?
  n.callMethod.apply(n,arguments):n.queue.push(arguments)};
  if(!f._fbq)f._fbq=n;n.push=n;n.loaded=!0;n.version='2.0';
  n.queue=[];t=b.createElement(e);t.async=!0;
  t.src=v;s=b.getElementsByTagName(e)[0];
  s.parentNode.insertBefore(t,s)}(window, document,'script',
  'https://connect.facebook.net/en_US/fbevents.js');
  fbq('init', 'XXXXXXXXXXXXXXX');
  fbq('track', 'PageView');
</script>
<noscript><img height="1" width="1" style="display:none"
  src="https://www.facebook.com/tr?id=XXXXXXXXXXXXXXX&ev=PageView&noscript=1"
/></noscript>
```

### Eventos personalizados

```html
<script>
  document.addEventListener('DOMContentLoaded', function () {
    document.querySelectorAll('[data-action="add-to-cart"], .js-add-to-cart').forEach(function (button) {
      button.addEventListener('click', function () {
        fbq('track', 'AddToCart');
      });
    });

    var checkoutButton = document.querySelector('.js-checkout-button');
    if (checkoutButton) {
      checkoutButton.addEventListener('click', function () {
        fbq('track', 'InitiateCheckout');
      });
    }

    document.addEventListener('purchaseCompleted', function () {
      fbq('track', 'Purchase');
    });

    document.querySelectorAll('.whatsapp-cta').forEach(function (button) {
      button.addEventListener('click', function () {
        fbq('trackCustom', 'WholesaleWhatsAppClick');
        if (typeof gtag === 'function') {
          gtag('event', 'wholesale_whatsapp_click', {
            event_category: 'Mayorista',
            event_label: button.href
          });
        }
      });
    });
  });
</script>
```
