# Style.css

De styleguide zit in [src/lib/assets/style.css](https://github.com/vsheo/your-tribe-for-life-profile-card/blob/main/src/lib/assets/style.css)

- In deze style sheet staat een reset voor margins en paddings.

- daarnaast staan alle font-families, font-sizes, font-weight en line-heights als custom properties
  - [link naar custom properties](https://github.com/vsheo/your-tribe-for-life-profile-card/blob/5047f39e140a90cb2ffcba22a674b36170889a86/src/lib/assets/style.css#L12-L22)
  - [link naar font-face](https://github.com/vsheo/your-tribe-for-life-profile-card/blob/5047f39e140a90cb2ffcba22a674b36170889a86/src/lib/assets/style.css#L48-L70)
  - om deze font te grbuiken op de website heb ik classes gemaakt, afhankelijk van welke class op de body staat veranderd de font van alle tekst
    - [link naar code](https://github.com/vsheo/your-tribe-for-life-profile-card/blob/5047f39e140a90cb2ffcba22a674b36170889a86/src/lib/assets/style.css#L73-L89)

video veranderen van fonts


- en als laatst staan hier ook alle kleuren in classes, met custom properties daarin.
in deze classes hebben de custom properties dezelfde naam, maar andere waardes,
  - [link naar code](https://github.com/vsheo/your-tribe-for-life-profile-card/blob/5047f39e140a90cb2ffcba22a674b36170889a86/src/lib/assets/style.css#L26-L45)
  - deze classes worden toegevoegd aan de body
- om alle kleuren te veranderen op de website heb ik in CSS ervoor gezordg dan de custom properties gebruikt worden bij alle `color` en `background-color` zodat deze van waarde veranderen als er een andere kleuren class (palette) wordt toe gevoegd op de body
  - [classes op body](https://github.com/vsheo/your-tribe-for-life-profile-card/blob/5047f39e140a90cb2ffcba22a674b36170889a86/src/app.html#L10)
  - [voorbeeld CSS op een element](https://github.com/vsheo/your-tribe-for-life-profile-card/blob/5047f39e140a90cb2ffcba22a674b36170889a86/src/routes/%2Bpage.svelte#L48)


Om Style.css te grbuiken wordt het in [+layout.svelte geimporteed](https://github.com/vsheo/your-tribe-for-life-profile-card/blob/5047f39e140a90cb2ffcba22a674b36170889a86/src/routes/%2Blayout.svelte#L3) met Js
Hierna kan je CSS die hierin staat op alle pagina's van de website gebruikt worden.



video veranderen van kleuren
