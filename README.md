# DevFolio

**Live:** https://noura-saad19.github.io/DevFolio/

A personal portfolio page built from the DevFolio Bootstrap template.

**Stack:** HTML5, CSS3, Bootstrap 5.0.2, Font Awesome Free 5.15.3, and one utility stylesheet loaded from w3schools.com. The only scripts are Bootstrap and Popper.

**What is on the page:**
- `index.html` in the root is only a redirect into `HTML/index.html`, where the page lives.
- Header with the name, the role and the menu.
- `#about` bio, photo and skill bars.
- `#SERVICES` six services with icons.
- `#COUNTER` counters for projects, clients and awards.
- `#PROTOFILO` six portfolio cards with hover overlays.
- Testimonial carousel with two quotes.
- `#BLOG` three blog teasers.
- `#CONTACT` contact form layout, visual only, it sends nothing, then the footer.

**Files:**

```
index.html                 redirect into HTML/
HTML/index.html            the page itself
CSS/bootstrap.css          Bootstrap 5
CSS/all.min.css            Font Awesome 5
CSS/font-awesome.min.css   Font Awesome 4.7, for the older icons
CSS/style.css              the site's own styles
JavaScript/bootstrap.min.js, JavaScript/popper.min.js   Bootstrap
images/                    photos and the favicon
webfonts/                  the icon font files
```

**Run it locally:**
1. `git clone https://github.com/Noura-Saad19/DevFolio.git`
2. `cd DevFolio`
3. Start a static server: `python3 -m http.server 8000` (on Windows use `py -m http.server 8000`).
4. Open http://localhost:8000, which redirects to `/HTML/index.html`.
5. Stop the server with Ctrl+C when you are done.

Double-clicking the root `index.html` opens the site too, because the redirect is a relative one. `HTML/index.html` also links `https://www.w3schools.com/w3css/4/w3.css`, so that one stylesheet needs an internet connection; offline the page still renders, without the utilities it provides.

**Responsive layout:** the page was laid out for a desktop only. It now fits from a 360px phone up to a wide desktop: the hero headline scales with the screen instead of a fixed 4.5rem, the contact card no longer collapses to a 68px column on a phone (the section padding, the container, the `m-5` card and the column padding were stacking up), the address line wraps instead of pushing the page 29px wider than the screen, and the image links, the round icon links and the "read more" links are at least 44px so they can be tapped. Nothing in the copy, the images or the Bootstrap version changed.

**Nav bar:** the bar is fixed, so it now has its own surface instead of floating transparent over the page: a dark bar with a soft shadow and a little less padding on wide screens. Below 992px the open menu is its own panel under the bar with a solid dark background, so the links no longer sit on top of the hero photo.

**Hero typewriter:** the headline under the name used a 3 second CSS animation with 60 keyframe steps, which read as a blur. It is now a small inline script that types 100ms per letter and holds each word for 1.5 seconds before the next one, and it respects `prefers-reduced-motion` by showing the first word straight away.

**Portfolio cards:** the six work cards wrapped their images in `<a href="">` and their round icon in `<a href="#">`, so every click reloaded the page and jumped to the top. With no project pages to point at, the links are gone and the cards stay as they are: same images, same titles, same layout.

**Blog cards:** on a phone the stacked cards touched each other; they now have a 24px gap between them.

The `DROP DOWN` menu in the nav was a template placeholder: eight items, all pointing at `#`, with no section behind any of them. It is gone, so the menu is the six sections that exist. The footer credit also linked to `#`; the text stays, the link does not.

The three blog cards also linked their image, title and author to `#`. The links are gone and the cards stay; the title and the author name keep their 20px size and the title keeps its line box, so the cards look the same as before.
