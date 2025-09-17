De website is responsive voor devices vanaf 320px breed.

- de profile kaart heeft een max width waardoor het kleiner is op smalere schermen en op laptop een stuk breder is.


- de 'change the page' section is een grid met auto columns waardoor het vanzelf een tweede kolom maakt wanneer er plaats is daarvoor, hierdoor heb ik geen media queery nodig deze section te veranderen voor grotere schermen
  - [link naar grid](https://github.com/vsheo/your-tribe-for-life-profile-card/blob/5047f39e140a90cb2ffcba22a674b36170889a86/src/routes/%2Bpage.svelte#L121-L124)


- de fieldsets hebben een clamp op width en height, waardoor ze wat breder en langer worden op grotere schermen
  - [link naar clamp code](https://github.com/vsheo/your-tribe-for-life-profile-card/blob/5047f39e140a90cb2ffcba22a674b36170889a86/src/lib/components/Fieldset.svelte#L78-L79)

Responsive video:

