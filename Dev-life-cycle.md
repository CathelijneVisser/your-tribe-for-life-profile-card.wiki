# Analyseren

Ik heb de definitions of done doorgelezen. En in mijn wiki gezet zodat ik ze makelijk terug kan vinden.
Ik heb de bronnen die aangeleverd zijn door school en nog een paar eigen bronnen doorgelezen. 
En ik heb een project board gemaakt met alle taken. https://github.com/users/CathelijneVisser/projects/3 

# Ontwerpen

Ik heb een schets gemaakt voor mijn profile card. Ik heb besloten om 3 kaartjes met informatie te maken waarbij het eerste kaartje een naam en foto heeft. Het tweede kaartje wat informatie over mij en op het derde kaartje staan contactgegevens.

![E51B28C3-0B1E-4889-8C31-2F562644690A](https://github.com/CathelijneVisser/your-tribe-for-life-profile-card/assets/112855711/003dc73f-d4bd-4848-aea3-abd492a61e0c)

Ik heb een ontwerp gemaakt, ik heb besloten om als achtergrond een zelfgemaakte tekening te plaatsten zodat het visitekaartje wat persoonlijker word. Ik had bedacht om de achtergrond naar benede te laten bewegen. En als je naar benede scrolled op mobile dat de site automatisch naar het volgende kaartje scrolled.

![A786492E-5C75-404E-9655-7A84FCA935EE](https://github.com/CathelijneVisser/your-tribe-for-life-profile-card/assets/112855711/2885f01f-da5a-4ce5-bc2a-1f06f0429c55)

Ik had even snel een breakdown voor de html en een beetje css gemaakt zodat ik daar minder over na hoeft te denken en mij beter kan focussen op prismic en sveltekit.

# Bouwen

Ik ben begonnen nadat ik de bronnen had bekeken. Ik heb eerst de reposetory geforked, toen heb ik geprobeerd sveltekit te instaleren. Ik had eerst per ongeluk bij het instaleren een nieuwe map in de reposetory gezet, dus toen moest ik de reposetory verwijderen. Toen heb ik opnieuw de reposetory geforked. Ik heb eerst bij mijn repository svelte geinstaleerd door middel van deze regel in de terminal:
<pre>npm create svelte@latest</pre>

Daarna heb ik de slice machine geinstaleerd.
<pre>npx @slicemachine/init@latest</pre>

Toen heb ik de slicemachine opgestart en gekoppeld aan een prismic repository. Ik heb data in prismic gezet. Ik ben begonnen met de html voor de kaartjes neer zetten.

Ik had problemen met de data fetchen omdat ik in prismic een name en uid anders waren. 

Daarna heb ik de data bij de html erin gegooid en css toegevoegd.

Ik heb 

# Integreren
Ik heb in een bron gevonden dat ik Netlify of Vercel kan gebruiken om mijn website via github live te zetten. Ik had eerst Netlify geprobeerd, maar daarbij kon hij niet bij de server. Dus toen heb ik vercel geprobeert. Daar had ik ook een error, na even googlen bleek ik het bestand svelte.config.js nodig te hebben. Nadat ik die erin had gezet lukte het om hem live te zetten.

# Testen
<img src="https://github.com/CathelijneVisser/your-tribe-for-life-profile-card/assets/112855711/a526a2a5-4571-4a45-a128-40bcbec28020">
Ik heb een lighthouse accessibilty en performance test gedaan. Mijn performance score was 100 en mijn accessibilty score was 96 omdat ik vergeten was om mijn pagina een title te geven. Ik heb dit aangepast en nu is het wel een 100.

Er zijn geen interacitve elementen dus er is ook nergens een focus.

Ik heb mijn site door een html validator gegooid. Ik heb geen headings in mijn section en ik gebruik trailing slashes. Dat zijn mijn enige errors. Ik heb geen headings nodig in mijn section en de trailing slashes komen voornamelijk door sveltekit.
<img src="https://github.com/CathelijneVisser/your-tribe-for-life-profile-card/assets/112855711/f0a7cff2-9717-4d88-a2f4-f2e46689b7fd" alt="">


# Bronnen
Zelf gevonden bronnen:

https://prismic.io/blog/svelte-sveltekit-tutorial#create-a-layout

https://github.com/sveltejs/kit/tree/master/packages/adapter-vercel#readme

Door school aangeboden bronnen:

https://learn.svelte.dev/tutorial/welcome-to-svelte

https://developer.mozilla.org/en-US/docs/Learn/Tools_and_testing/Client-side_JavaScript_frameworks/Svelte_getting_started

https://prismic.io/docs/svelte

https://prismic.io/academy/prismic-and-nextjs/1-overview/1-intro
