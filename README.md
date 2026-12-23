# Product newsletter | HTML email

An independent Apple-themed exercise in presenting three related products in one email. The banner scales with its container up to 600 pixels. Media queries at 600 and 400 pixels adjust the product layout. Resize the page and check the Watch, AirPods and band sections in sequence.

Images are local to `img/`. Replace placeholder links and footer details before adapting the template for a send.

## Run locally

From the repository root with Python 3 installed, run

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [localhost:8000](http://localhost:8000/) or open `index.html` directly. No package installation or build is required.

## Browser checks

Chromium at 320, 375, 768 and 1280 CSS pixels loaded all local images without horizontal overflow. Gmail, Outlook and Apple Mail rendering remain untested. Check a real test send with images disabled and in dark mode before reuse.

![Desktop browser preview of the newsletter](preview.png)
