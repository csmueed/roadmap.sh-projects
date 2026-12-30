# Contact Form

An accessible, semantic HTML contact form built without CSS or JavaScript. Part of the [roadmap.sh Contact Form](https://roadmap.sh/projects/contact-form) project.

## Features
- Semantic HTML structure (`header`, `nav`, `main`, `footer`)
- Paired `<label>` elements using `for`/`id`
- Grouped radio buttons inside `<fieldset>` with `<legend>`
- Native browser validation (`required`, `minlength`, `type="email"`)
- Proper `name`/`value` pairs configured for `POST` submission

## Usage
1. Open `index.html` in a browser.
2. Open DevTools → **Network** tab and check **Preserve log**.
3. Fill out and submit the form to inspect the outgoing request payload.