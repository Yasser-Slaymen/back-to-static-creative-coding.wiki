* ### analyseren
Ik begon aan deze opdracht  met zoeken naar inspiratie op het gebied van micri interactions  gewoon opzoek gaan naar geanimeerde websites waar ik ideeën vandaan kon halen.Toen ik eenmaal inspiratie had gevonden begon ik met het schetsen van een aantal ideeën, zodat ik een visueel beeld kreeg bij mijn ideeën.
inspratie Exampls:[vev.design](https://www.vev.design/lp/scrollytelling/?utm_source=google&utm_medium=cpc&utm_campaign=Leads&utm_content=Scrollytelling&utm_ad=554242304637&utm_term=scrolling%20website%20design&matchtype=p&device=c&GeoLoc=9050778&placement=&network=g&campaign_id=1649519484&adset_id=68869390211&ad_id=554242304637&gclid=CjwKCAiAwc-dBhA7EiwAxPRylJBepjwRdhNUCek0LNFoDNqNHBaA9aAUE6VRns_6DpDsr9KfCO7wXBoCsKUQAvD_BwE)

* ### ontwerpen

![w1](https://user-images.githubusercontent.com/90189815/209240330-7a3fc330-844d-432a-9167-feff9269fa26.jpg)

* ### bouween
Ik begon met de bouwfase binnen deze applicatie door gebaseerde sveltekit app op te zetten. Vervolgens maakte ik in sveltekit vier verschillende pagina's de eerste was de homepagina met title en drie button leiden tot ander pagina's. De rest van de pagina's, elke pagina, is als een andere animatie elke week. hier gebruik ik javascript library Gsap voor animeren de elementen
Zie hieronder een stukje code die het gewenste effect realiseert:

```<script>
  import gsap from 'gsap';
  import { onMount } from "svelte";
  onMount(() => {
    gsap.to("footer", { duration: 8, x: 0, delay: "3", ease: "elastic" });
    gsap.from(".listItemsfoot", {
      duration: 1.5,
      opacity: 0,
      delay: "1.5",
      stagger: 1,
    });
  });
</script>

<footer>
  <ul>
    <li class="listItemsfoot"><a href="/">Home</a></li>
    <li class="listItemsfoot"><a href="/">About</a></li>
    <li class="listItemsfoot"><a href="/">Contact</a></li>
    <li class="listItemsfoot"><a href="/">E-mal</a></li>
  </ul>
</footer> 
```


* ### Integreren
Voor het integreren van dit project heb ik het simpel gehouden, zoals in voorgaande sprints door Vercel te gebruiken. mijn website stond online en is te bezoeken op [Creative - coding](https://back-to-static-creative-coding-eight.vercel.app/)
