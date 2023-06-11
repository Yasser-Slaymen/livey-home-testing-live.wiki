### Onderzoek naar het gebruik van WordPress als CMS met een ReactJS-app waarin de inhoud kan worden aangepast via WordPress

1. Inleiding:
WordPress is een veelgebruikt Content Management System (CMS) dat bekend staat om zijn gebruiksvriendelijkheid en brede functionaliteit. ReactJS daarentegen is een JavaScript-bibliotheek voor het bouwen van dynamische gebruikersinterfaces. Het doel van dit onderzoek is om te onderzoeken hoe WordPress als CMS kan worden gebruikt om de inhoud van een ReactJS-app aan te passen.
2. Integratie van ReactJS met WordPress:
ReactJS kan worden geïntegreerd met WordPress door middel van de WordPress REST API. Deze API biedt endpoints waarmee gegevens vanuit WordPress kunnen worden opgehaald en weergegeven in een ReactJS-app. Het biedt functionaliteiten zoals het ophalen van berichten, pagina's, aangepaste berichttypes en taxonomieën.
3. Ontwikkeling van de ReactJS-app:
Om de integratie tussen WordPress en ReactJS mogelijk te maken, moet een ReactJS-app worden opgezet. Dit kan worden gedaan met behulp van tools zoals Create React App. Vervolgens kunnen React-componenten worden ontwikkeld om de inhoud van WordPress op een dynamische manier weer te geven. Door gebruik te maken van de REST API kunnen de gegevens van WordPress in realtime worden opgehaald en bijgewerkt.
4. Integratie van het WordPress CMS:
WordPress fungeert als het CMS waarin de inhoud van de ReactJS-app kan worden aangepast. Gebruikers kunnen berichten, pagina's en andere inhoudstypen maken en bewerken via de gebruiksvriendelijke WordPress-interface. Daarnaast biedt WordPress de mogelijkheid om taxonomieën te beheren, zoals categorieën en tags. Extra functionaliteiten kunnen worden toegevoegd met behulp van WordPress-plugins, zoals formulierbeheer, mediabeheer en SEO-instellingen.
5. Voordelen van deze benadering:
Het gebruik van WordPress als CMS in combinatie met een ReactJS-app biedt verschillende voordelen:
- Gebruiksgemak: WordPress biedt een intuïtieve interface voor inhoudsbeheerders, waardoor ze gemakkelijk de inhoud van de app kunnen aanpassen zonder technische kennis van ReactJS.
- Flexibiliteit: WordPress biedt een breed scala aan functionaliteiten en kan worden aangepast aan specifieke behoeften met behulp van thema's en plugins.
- Efficiëntie: Door het gebruik van WordPress als CMS kunnen inhoudsbeheerders de app zelf aanpassen en bijwerken, waardoor de time-to-market wordt verkort.
1. Nadelen en beperkingen:
Hoewel deze benadering verschillende voordelen biedt, zijn er ook enkele nadelen en beperkingen:
- Extra ontwikkelingsinspanning: Er is extra ontwikkelingsinspanning nodig om de integratie tussen WordPress en ReactJS tot stand te brengen.
- Complexiteit van aangepaste gegevenstypen: Het beheren van aangepaste gegevenstypen in ReactJS via WordPress kan uitdagend zijn en vereist mogelijk aangepaste ontwikkeling.
- Beperkingen in interacties: Het beheren van complexe interacties binnen de ReactJS-app via WordPress kan

### Opstakels

Een van de uitdagingen is dat de API standaard alle inhoud in een enkel verzoek teruggeeft, inclusief alle berichten, pagina's en bijbehorende gegevens.

```graphql
{
    "id": 43826,
    "date": "2023-06-08T13:25:07",
    "date_gmt": "2023-06-08T13:25:07",
    "guid": {
      "rendered": "https://www.liveryvideo.com/?page_id=43826"
    },
    "modified": "2023-06-09T09:39:20",
    "modified_gmt": "2023-06-09T09:39:20",
    "slug": "livery-postcards",
    "status": "publish",
    "type": "page",
    "link": "https://www.liveryvideo.com/livery-postcards/",
    "title": {
      "rendered": "Livery &#8211; postcards"
    },
    "content": {
      "rendered": "\t\t<div data-elementor-type=\"wp-page\" data-elementor-id=\"43826\" class=\"elementor elementor-43826\">\n\t\t\t\t\t\t\t\t\t<section class=\"elementor-section elementor-top-section elementor-element elementor-element-67db69a3 uitgelichte-foto elementor-section-boxed elementor-section-height-default elementor-section-height-default\" data-id=\"67db69a3\" data-element_type=\"section\" data-settings=\"{&quot;background_background&quot;:&quot;classic&quot;}\">\n\t\t\t\t\t\t\t<div class=\"elementor-background-overlay\"></div>\n\t\t\t\t\t\t\t<div class=\"elementor-container elementor-column-gap-default\">\n\t\t\t\t\t<div class=\"elementor-column elementor-col-100 elementor-top-column elementor-element elementor-element-5b24c039\" data-id=\"5b24c039\" data-element_type=\"column\">\n\t\t\t<div class=\"elementor-widget-wrap elementor-element-populated\">\n\t\t\t\t\t\t\t\t<section class=\"elementor-section elementor-inner-section elementor-element elementor-element-7e973e4 elementor-section-boxed elementor-section-height-default elementor-section-height-default\" data-id=\"7e973e4\" data-element_type=\"section\">\n\t\t\t\t\t\t<div class=\"elementor-container elementor-column-gap-default\">\n\t\t\t\t\t<div class=\"elementor-column elementor-col-50 elementor-inner-column elementor-element elementor-element-23be1be\" data-id=\"23be1be\" data-element_type=\"column\">\n\t\t\t<div class=\"elementor-widget-wrap elementor-element-populated\">\n\t\t\t\t\t\t\t\t<div class=\"elementor-element elementor-element-a7628da elementor-widget elementor-widget-heading\" data-id=\"a7628da\" data-element_type=\"widget\" data-widget_type=\"heading.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t<h3 class=\"elementor-heading-title elementor-size-default\">Livery Interactive video cloud</h3>\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t<div class=\"elementor-element elementor-element-6639836 elementor-widget elementor-widget-heading\" data-id=\"6639836\" data-element_type=\"widget\" data-widget_type=\"heading.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t<h1 class=\"elementor-heading-title elementor-size-default\">Interactive live streaming solution that powers your live experiences</h1>\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t<div class=\"elementor-element elementor-element-feda88c elementor-widget elementor-widget-text-editor\" data-id=\"feda88c\" data-element_type=\"widget\" data-widget_type=\"text-editor.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t\t\t\t\t<p>Enjoy worry-free low latency, synchronized, and interactive video without breaking the bank. We created Livery to be the most versatile, affordable, and powerful way to engage your audience with live video, sound, and interactivity.</p><p>We are here to maximize your livestream results. Whether your goal is to make more sales, improve the learning experience, or create an engaging and memorable event, Livery will help you do it.</p>\t\t\t\t\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t\t</div>\n\t\t</div>\n\t\t\t\t<div class=\"elementor-column elementor-col-50 elementor-inner-column elementor-element elementor-element-5b37fc0\" data-id=\"5b37fc0\" data-element_type=\"column\">\n\t\t\t<div class=\"elementor-widget-wrap elementor-element-populated\">\n\t\t\t\t\t\t\t\t<div class=\"elementor-element elementor-element-2f73293 elementor-widget__width-inherit elementor-absolute elementor-widget elementor-widget-image\" data-id=\"2f73293\" data-element_type=\"widget\" data-settings=\"{&quot;_position&quot;:&quot;absolute&quot;}\" data-widget_type=\"image.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t<img decoding=\"async\" width=\"1458\" height=\"992\" src=\"https://www.liveryvideo.com/wp-content/uploads/2022/02/visualLiveShopping.png\" class=\"attachment-full size-full wp-image-17045\" alt=\"\" srcset=\"https://www.liveryvideo.com/wp-content/uploads/2022/02/visualLiveShopping.png 1458w, https://www.liveryvideo.com/wp-content/uploads/2022/02/visualLiveShopping-300x204.png 300w, https://www.liveryvideo.com/wp-content/uploads/2022/02/visualLiveShopping-1024x697.png 1024w, https://www.liveryvideo.com/wp-content/uploads/2022/02/visualLiveShopping-768x523.png 768w\" sizes=\"(max-width: 1458px) 100vw, 1458px\" />\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t\t</div>\n\t\t</div>\n\t\t\t\t\t\t\t</div>\n\t\t</section>\n\t\t\t\t\t</div>\n\t\t</div>\n\t\t\t\t\t\t\t</div>\n\t\t</section>\n\t\t\t\t<section class=\"elementor-section elementor-top-section elementor-element elementor-element-81c14fe elementor-section-boxed elementor-section-height-default elementor-section-height-default\" data-id=\"81c14fe\" data-element_type=\"section\" data-settings=\"{&quot;background_background&quot;:&quot;classic&quot;}\">\n\t\t\t\t\t\t<div class=\"elementor-container elementor-column-gap-default\">\n\t\t\t\t\t<div class=\"elementor-column elementor-col-100 elementor-top-column elementor-element elementor-element-3806a0c\" data-id=\"3806a0c\" data-element_type=\"column\">\n\t\t\t<div class=\"elementor-widget-wrap elementor-element-populated\">\n\t\t\t\t\t\t\t\t<section class=\"elementor-section elementor-inner-section elementor-element elementor-element-763ce8c elementor-section-boxed elementor-section-height-default elementor-section-height-default\" data-id=\"763ce8c\" data-element_type=\"section\">\n\t\t\t\t\t\t<div class=\"elementor-container elementor-column-gap-default\">\n\t\t\t\t\t<div class=\"elementor-column elementor-col-100 elementor-inner-column elementor-element elementor-element-5214421\" data-id=\"5214421\" data-element_type=\"column\">\n\t\t\t<div class=\"elementor-widget-wrap elementor-element-populated\">\n\t\t\t\t\t\t\t\t<div class=\"elementor-element elementor-element-8f65b7c elementor-widget elementor-widget-heading\" data-id=\"8f65b7c\" data-element_type=\"widget\" data-widget_type=\"heading.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t<h2 class=\"elementor-heading-title elementor-size-default\">The most versatile solution</h2>\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t<div class=\"elementor-element elementor-element-81c6a59 elementor-widget elementor-widget-heading\" data-id=\"81c6a59\" data-element_type=\"widget\" data-widget_type=\"heading.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t<h2 class=\"elementor-heading-title elementor-size-default\">Check out the postcards</h2>\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t<div class=\"elementor-element elementor-element-80f8624 elementor-widget elementor-widget-text-editor\" data-id=\"80f8624\" data-element_type=\"widget\" data-widget_type=\"text-editor.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t\t\t\t\t<p>Text&nbsp;</p>\t\t\t\t\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t\t</div>\n\t\t</div>\n\t\t\t\t\t\t\t</div>\n\t\t</section>\n\t\t\t\t<section class=\"elementor-section elementor-inner-section elementor-element elementor-element-301aa95 elementor-section-boxed elementor-section-height-default elementor-section-height-default\" data-id=\"301aa95\" data-element_type=\"section\">\n\t\t\t\t\t\t<div class=\"elementor-container elementor-column-gap-default\">\n\t\t\t\t\t<div class=\"elementor-column elementor-col-25 elementor-inner-column elementor-element elementor-element-b5f94a0\" data-id=\"b5f94a0\" data-element_type=\"column\">\n\t\t\t<div class=\"elementor-widget-wrap elementor-element-populated\">\n\t\t\t\t\t\t\t\t<div class=\"elementor-element elementor-element-25d5f74 elementor-widget elementor-widget-image\" data-id=\"25d5f74\" data-element_type=\"widget\" data-widget_type=\"image.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t<img decoding=\"async\" width=\"800\" height=\"360\" src=\"https://www.liveryvideo.com/wp-content/uploads/2023/02/QualityVideo.jpg\" class=\"attachment-large size-large wp-image-39113\" alt=\"\" srcset=\"https://www.liveryvideo.com/wp-content/uploads/2023/02/QualityVideo.jpg 872w, https://www.liveryvideo.com/wp-content/uploads/2023/02/QualityVideo-300x135.jpg 300w, https://www.liveryvideo.com/wp-content/uploads/2023/02/QualityVideo-768x345.jpg 768w\" sizes=\"(max-width: 800px) 100vw, 800px\" />\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t<div class=\"elementor-element elementor-element-df1e969 elementor-widget elementor-widget-heading\" data-id=\"df1e969\" data-element_type=\"widget\" data-widget_type=\"heading.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t<h4 class=\"elementor-heading-title elementor-size-default\">IT-Exect</h4>\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t<div class=\"elementor-element elementor-element-db2f584 black-text-button elementor-widget elementor-widget-text-editor\" data-id=\"db2f584\" data-element_type=\"widget\" data-widget_type=\"text-editor.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t\t\t\t\t<p style=\"text-align: center;\"><a href=\"http://liveryvideo.com/video\" target=\"_blank\" rel=\"noopener\">Learn more</a></p>\t\t\t\t\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t\t</div>\n\t\t</div>\n\t\t\t\t<div class=\"elementor-column elementor-col-25 elementor-inner-column elementor-element elementor-element-7ed9bab\" data-id=\"7ed9bab\" data-element_type=\"column\">\n\t\t\t<div class=\"elementor-widget-wrap elementor-element-populated\">\n\t\t\t\t\t\t\t\t<div class=\"elementor-element elementor-element-7071394 elementor-widget elementor-widget-image\" data-id=\"7071394\" data-element_type=\"widget\" data-widget_type=\"image.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t<img decoding=\"async\" width=\"800\" height=\"780\" src=\"https://www.liveryvideo.com/wp-content/uploads/2023/05/Secret-weapon.jpg\" class=\"attachment-large size-large wp-image-43697\" alt=\"\" srcset=\"https://www.liveryvideo.com/wp-content/uploads/2023/05/Secret-weapon.jpg 871w, https://www.liveryvideo.com/wp-content/uploads/2023/05/Secret-weapon-300x292.jpg 300w, https://www.liveryvideo.com/wp-content/uploads/2023/05/Secret-weapon-768x749.jpg 768w\" sizes=\"(max-width: 800px) 100vw, 800px\" />\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t<div class=\"elementor-element elementor-element-9944ca7 elementor-widget elementor-widget-heading\" data-id=\"9944ca7\" data-element_type=\"widget\" data-widget_type=\"heading.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t<h4 class=\"elementor-heading-title elementor-size-default\">AGENCIES</h4>\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t<div class=\"elementor-element elementor-element-91cf5bd black-text-button elementor-widget elementor-widget-text-editor\" data-id=\"91cf5bd\" data-element_type=\"widget\" data-widget_type=\"text-editor.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t\t\t\t\t<p style=\"text-align: center;\"><a href=\"https://www.liveryvideo.com/livery-for-agencies/\" target=\"_blank\" rel=\"noopener\">Learn more</a></p>\t\t\t\t\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t\t</div>\n\t\t</div>\n\t\t\t\t<div class=\"elementor-column elementor-col-25 elementor-inner-column elementor-element elementor-element-4b7180d\" data-id=\"4b7180d\" data-element_type=\"column\">\n\t\t\t<div class=\"elementor-widget-wrap elementor-element-populated\">\n\t\t\t\t\t\t\t\t<div class=\"elementor-element elementor-element-1e7bad7 elementor-widget elementor-widget-image\" data-id=\"1e7bad7\" data-element_type=\"widget\" data-widget_type=\"image.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t<img decoding=\"async\" width=\"572\" height=\"414\" src=\"https://www.liveryvideo.com/wp-content/uploads/2023/06/Scherm­afbeelding-2023-06-08-om-15.49.00.png\" class=\"attachment-large size-large wp-image-43835\" alt=\"\" srcset=\"https://www.liveryvideo.com/wp-content/uploads/2023/06/Scherm­afbeelding-2023-06-08-om-15.49.00.png 572w, https://www.liveryvideo.com/wp-content/uploads/2023/06/Scherm­afbeelding-2023-06-08-om-15.49.00-300x217.png 300w\" sizes=\"(max-width: 572px) 100vw, 572px\" />\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t<div class=\"elementor-element elementor-element-295e542 elementor-widget elementor-widget-heading\" data-id=\"295e542\" data-element_type=\"widget\" data-widget_type=\"heading.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t<h4 class=\"elementor-heading-title elementor-size-default\">Big waves</h4>\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t<div class=\"elementor-element elementor-element-6a6b2cf black-text-button elementor-widget elementor-widget-text-editor\" data-id=\"6a6b2cf\" data-element_type=\"widget\" data-widget_type=\"text-editor.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t\t\t\t\t<p style=\"text-align: center;\"><a href=\"https://www.liveryvideo.com/livery-for-publishers/\" target=\"_blank\" rel=\"noopener\">Learn more</a></p>\t\t\t\t\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t\t</div>\n\t\t</div>\n\t\t\t\t<div class=\"elementor-column elementor-col-25 elementor-inner-column elementor-element elementor-element-774e940\" data-id=\"774e940\" data-element_type=\"column\">\n\t\t\t<div class=\"elementor-widget-wrap elementor-element-populated\">\n\t\t\t\t\t\t\t\t<div class=\"elementor-element elementor-element-815cdd4 elementor-widget elementor-widget-image\" data-id=\"815cdd4\" data-element_type=\"widget\" data-widget_type=\"image.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t<img decoding=\"async\" width=\"520\" height=\"388\" src=\"https://www.liveryvideo.com/wp-content/uploads/2023/06/Scherm­afbeelding-2023-06-08-om-15.49.08.png\" class=\"attachment-full size-full wp-image-43834\" alt=\"\" srcset=\"https://www.liveryvideo.com/wp-content/uploads/2023/06/Scherm­afbeelding-2023-06-08-om-15.49.08.png 520w, https://www.liveryvideo.com/wp-content/uploads/2023/06/Scherm­afbeelding-2023-06-08-om-15.49.08-300x224.png 300w\" sizes=\"(max-width: 520px) 100vw, 520px\" />\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t<div class=\"elementor-element elementor-element-1084aaa elementor-widget elementor-widget-heading\" data-id=\"1084aaa\" data-element_type=\"widget\" data-widget_type=\"heading.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t<h4 class=\"elementor-heading-title elementor-size-default\">100% ownership</h4>\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t<div class=\"elementor-element elementor-element-27094ea black-text-button elementor-widget elementor-widget-text-editor\" data-id=\"27094ea\" data-element_type=\"widget\" data-widget_type=\"text-editor.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t\t\t\t\t<p style=\"text-align: center;\"><a href=\"https://www.liveryvideo.com/livery_compared/livery-compared-to-social-video-streaming-solutions/\" target=\"_blank\" rel=\"noopener\">Learn more</a></p>\t\t\t\t\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t\t</div>\n\t\t</div>\n\t\t\t\t\t\t\t</div>\n\t\t</section>\n\t\t\t\t<section class=\"elementor-section elementor-inner-section elementor-element elementor-element-024bef9 elementor-section-boxed elementor-section-height-default elementor-section-height-default\" data-id=\"024bef9\" data-element_type=\"section\">\n\t\t\t\t\t\t<div class=\"elementor-container elementor-column-gap-default\">\n\t\t\t\t\t<div class=\"elementor-column elementor-col-25 elementor-inner-column elementor-element elementor-element-285654e\" data-id=\"285654e\" data-element_type=\"column\">\n\t\t\t<div class=\"elementor-widget-wrap elementor-element-populated\">\n\t\t\t\t\t\t\t\t<div class=\"elementor-element elementor-element-a2d6bbb elementor-widget elementor-widget-image\" data-id=\"a2d6bbb\" data-element_type=\"widget\" data-widget_type=\"image.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t<img decoding=\"async\" width=\"800\" height=\"717\" src=\"https://www.liveryvideo.com/wp-content/uploads/2023/06/group-9@3x-1024x918.png\" class=\"attachment-large size-large wp-image-43832\" alt=\"\" srcset=\"https://www.liveryvideo.com/wp-content/uploads/2023/06/group-9@3x-1024x918.png 1024w, https://www.liveryvideo.com/wp-content/uploads/2023/06/group-9@3x-300x269.png 300w, https://www.liveryvideo.com/wp-content/uploads/2023/06/group-9@3x-768x688.png 768w, https://www.liveryvideo.com/wp-content/uploads/2023/06/group-9@3x.png 1362w\" sizes=\"(max-width: 800px) 100vw, 800px\" />\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t<div class=\"elementor-element elementor-element-0901e1e elementor-widget elementor-widget-heading\" data-id=\"0901e1e\" data-element_type=\"widget\" data-widget_type=\"heading.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t<h4 class=\"elementor-heading-title elementor-size-default\">Shoppable video for BF/CM</h4>\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t<div class=\"elementor-element elementor-element-4dfcad6 black-text-button elementor-widget elementor-widget-text-editor\" data-id=\"4dfcad6\" data-element_type=\"widget\" data-widget_type=\"text-editor.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t\t\t\t\t<p style=\"text-align: center;\"><a href=\"https://www.liveryvideo.com/livery-usp-black-friday/\" target=\"_blank\" rel=\"noopener\">Learn more</a></p>\t\t\t\t\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t\t</div>\n\t\t</div>\n\t\t\t\t<div class=\"elementor-column elementor-col-25 elementor-inner-column elementor-element elementor-element-ed980c0\" data-id=\"ed980c0\" data-element_type=\"column\">\n\t\t\t<div class=\"elementor-widget-wrap elementor-element-populated\">\n\t\t\t\t\t\t\t\t<div class=\"elementor-element elementor-element-f399570 elementor-widget elementor-widget-image\" data-id=\"f399570\" data-element_type=\"widget\" data-widget_type=\"image.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t<img decoding=\"async\" width=\"1274\" height=\"870\" src=\"https://www.liveryvideo.com/wp-content/uploads/2023/06/Scherm­afbeelding-2023-06-08-om-15.46.12.png\" class=\"attachment-full size-full wp-image-43833\" alt=\"\" srcset=\"https://www.liveryvideo.com/wp-content/uploads/2023/06/Scherm­afbeelding-2023-06-08-om-15.46.12.png 1274w, https://www.liveryvideo.com/wp-content/uploads/2023/06/Scherm­afbeelding-2023-06-08-om-15.46.12-300x205.png 300w, https://www.liveryvideo.com/wp-content/uploads/2023/06/Scherm­afbeelding-2023-06-08-om-15.46.12-1024x699.png 1024w, https://www.liveryvideo.com/wp-content/uploads/2023/06/Scherm­afbeelding-2023-06-08-om-15.46.12-768x524.png 768w\" sizes=\"(max-width: 1274px) 100vw, 1274px\" />\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t<div class=\"elementor-element elementor-element-0abe160 elementor-widget elementor-widget-heading\" data-id=\"0abe160\" data-element_type=\"widget\" data-widget_type=\"heading.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t<h4 class=\"elementor-heading-title elementor-size-default\">Online tastings</h4>\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t<div class=\"elementor-element elementor-element-99c5631 black-text-button elementor-widget elementor-widget-text-editor\" data-id=\"99c5631\" data-element_type=\"widget\" data-widget_type=\"text-editor.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t\t\t\t\t<p style=\"text-align: center;\"><a href=\"https://www.liveryvideo.com/livery-usp-online-tastings/\" target=\"_blank\" rel=\"noopener\">Learn more</a></p>\t\t\t\t\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t\t</div>\n\t\t</div>\n\t\t\t\t<div class=\"elementor-column elementor-col-25 elementor-inner-column elementor-element elementor-element-347fe12\" data-id=\"347fe12\" data-element_type=\"column\">\n\t\t\t<div class=\"elementor-widget-wrap elementor-element-populated\">\n\t\t\t\t\t\t\t\t<div class=\"elementor-element elementor-element-91340a6 elementor-widget elementor-widget-image\" data-id=\"91340a6\" data-element_type=\"widget\" data-widget_type=\"image.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t<img decoding=\"async\" width=\"910\" height=\"976\" src=\"https://www.liveryvideo.com/wp-content/uploads/2023/05/Scherm­afbeelding-2023-05-12-om-12.07.36.png\" class=\"attachment-full size-full wp-image-43341\" alt=\"\" srcset=\"https://www.liveryvideo.com/wp-content/uploads/2023/05/Scherm­afbeelding-2023-05-12-om-12.07.36.png 910w, https://www.liveryvideo.com/wp-content/uploads/2023/05/Scherm­afbeelding-2023-05-12-om-12.07.36-280x300.png 280w, https://www.liveryvideo.com/wp-content/uploads/2023/05/Scherm­afbeelding-2023-05-12-om-12.07.36-768x824.png 768w\" sizes=\"(max-width: 910px) 100vw, 910px\" />\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t<div class=\"elementor-element elementor-element-5b6df3d elementor-widget elementor-widget-heading\" data-id=\"5b6df3d\" data-element_type=\"widget\" data-widget_type=\"heading.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t<h4 class=\"elementor-heading-title elementor-size-default\">Corporate communication\n</h4>\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t<div class=\"elementor-element elementor-element-8ce25f3 black-text-button elementor-widget elementor-widget-text-editor\" data-id=\"8ce25f3\" data-element_type=\"widget\" data-widget_type=\"text-editor.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t\t\t\t\t<p style=\"text-align: center;\"><a href=\"https://www.liveryvideo.com/corporate-communication/\" target=\"_blank\" rel=\"noopener\">Learn more</a></p>\t\t\t\t\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t\t</div>\n\t\t</div>\n\t\t\t\t<div class=\"elementor-column elementor-col-25 elementor-inner-column elementor-element elementor-element-0a93fc1\" data-id=\"0a93fc1\" data-element_type=\"column\">\n\t\t\t<div class=\"elementor-widget-wrap elementor-element-populated\">\n\t\t\t\t\t\t\t\t<div class=\"elementor-element elementor-element-082327b elementor-widget elementor-widget-image\" data-id=\"082327b\" data-element_type=\"widget\" data-widget_type=\"image.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t<img decoding=\"async\" width=\"383\" height=\"274\" src=\"https://www.liveryvideo.com/wp-content/uploads/2023/05/friendly-warning.png\" class=\"attachment-full size-full wp-image-43480\" alt=\"\" srcset=\"https://www.liveryvideo.com/wp-content/uploads/2023/05/friendly-warning.png 383w, https://www.liveryvideo.com/wp-content/uploads/2023/05/friendly-warning-300x215.png 300w\" sizes=\"(max-width: 383px) 100vw, 383px\" />\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t<div class=\"elementor-element elementor-element-6f9698d elementor-widget elementor-widget-heading\" data-id=\"6f9698d\" data-element_type=\"widget\" data-widget_type=\"heading.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t<h4 class=\"elementor-heading-title elementor-size-default\">Corporate communication</h4>\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t<div class=\"elementor-element elementor-element-3bbc9cb black-text-button elementor-widget elementor-widget-text-editor\" data-id=\"3bbc9cb\" data-element_type=\"widget\" data-widget_type=\"text-editor.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t\t\t\t\t<p style=\"text-align: center;\"><a href=\"https://www.liveryvideo.com/corporate-communication/\" target=\"_blank\" rel=\"noopener\">Learn more</a></p>\t\t\t\t\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t\t</div>\n\t\t</div>\n\t\t\t\t\t\t\t</div>\n\t\t</section>\n\t\t\t\t<section class=\"elementor-section elementor-inner-section elementor-element elementor-element-0999ee0 elementor-section-boxed elementor-section-height-default elementor-section-height-default\" data-id=\"0999ee0\" data-element_type=\"section\">\n\t\t\t\t\t\t<div class=\"elementor-container elementor-column-gap-default\">\n\t\t\t\t\t<div class=\"elementor-column elementor-col-25 elementor-inner-column elementor-element elementor-element-88a7b1b\" data-id=\"88a7b1b\" data-element_type=\"column\">\n\t\t\t<div class=\"elementor-widget-wrap elementor-element-populated\">\n\t\t\t\t\t\t\t\t<div class=\"elementor-element elementor-element-c4eca6e elementor-widget elementor-widget-image\" data-id=\"c4eca6e\" data-element_type=\"widget\" data-widget_type=\"image.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t<img decoding=\"async\" width=\"812\" height=\"430\" src=\"https://www.liveryvideo.com/wp-content/uploads/2023/06/Scherm­afbeelding-2023-06-08-om-16.00.25.png\" class=\"attachment-full size-full wp-image-43836\" alt=\"\" srcset=\"https://www.liveryvideo.com/wp-content/uploads/2023/06/Scherm­afbeelding-2023-06-08-om-16.00.25.png 812w, https://www.liveryvideo.com/wp-content/uploads/2023/06/Scherm­afbeelding-2023-06-08-om-16.00.25-300x159.png 300w, https://www.liveryvideo.com/wp-content/uploads/2023/06/Scherm­afbeelding-2023-06-08-om-16.00.25-768x407.png 768w\" sizes=\"(max-width: 812px) 100vw, 812px\" />\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t<div class=\"elementor-element elementor-element-334f390 elementor-widget elementor-widget-heading\" data-id=\"334f390\" data-element_type=\"widget\" data-widget_type=\"heading.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t<h4 class=\"elementor-heading-title elementor-size-default\">Charity</h4>\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t<div class=\"elementor-element elementor-element-6f2a5ee black-text-button elementor-widget elementor-widget-text-editor\" data-id=\"6f2a5ee\" data-element_type=\"widget\" data-widget_type=\"text-editor.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t\t\t\t\t<p style=\"text-align: center;\"><a href=\"https://www.liveryvideo.com/livery-for-publishers/\" target=\"_blank\" rel=\"noopener\">Learn more</a></p>\t\t\t\t\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t\t</div>\n\t\t</div>\n\t\t\t\t<div class=\"elementor-column elementor-col-25 elementor-inner-column elementor-element elementor-element-fa25694\" data-id=\"fa25694\" data-element_type=\"column\">\n\t\t\t<div class=\"elementor-widget-wrap elementor-element-populated\">\n\t\t\t\t\t\t\t\t<div class=\"elementor-element elementor-element-17fc439 elementor-widget elementor-widget-image\" data-id=\"17fc439\" data-element_type=\"widget\" data-widget_type=\"image.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t<img decoding=\"async\" width=\"580\" height=\"302\" src=\"https://www.liveryvideo.com/wp-content/uploads/2023/02/LearningStep2.png\" class=\"attachment-full size-full wp-image-39119\" alt=\"\" srcset=\"https://www.liveryvideo.com/wp-content/uploads/2023/02/LearningStep2.png 580w, https://www.liveryvideo.com/wp-content/uploads/2023/02/LearningStep2-300x156.png 300w\" sizes=\"(max-width: 580px) 100vw, 580px\" />\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t<div class=\"elementor-element elementor-element-7e4fe75 elementor-widget elementor-widget-heading\" data-id=\"7e4fe75\" data-element_type=\"widget\" data-widget_type=\"heading.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t<h4 class=\"elementor-heading-title elementor-size-default\">e-Learning</h4>\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t<div class=\"elementor-element elementor-element-35029e9 black-text-button elementor-widget elementor-widget-text-editor\" data-id=\"35029e9\" data-element_type=\"widget\" data-widget_type=\"text-editor.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t\t\t\t\t<p style=\"text-align: center;\"><a href=\"https://www.liveryvideo.com/solution-livery-live-elearning/\" target=\"_blank\" rel=\"noopener\">Learn more</a></p>\t\t\t\t\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t\t</div>\n\t\t</div>\n\t\t\t\t<div class=\"elementor-column elementor-col-25 elementor-inner-column elementor-element elementor-element-3553434\" data-id=\"3553434\" data-element_type=\"column\">\n\t\t\t<div class=\"elementor-widget-wrap elementor-element-populated\">\n\t\t\t\t\t\t\t\t<div class=\"elementor-element elementor-element-3f3cc4c elementor-widget elementor-widget-image\" data-id=\"3f3cc4c\" data-element_type=\"widget\" data-widget_type=\"image.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t<img decoding=\"async\" width=\"610\" height=\"480\" src=\"https://www.liveryvideo.com/wp-content/uploads/2023/06/Scherm­afbeelding-2023-06-08-om-15.59.42.png\" class=\"attachment-full size-full wp-image-43838\" alt=\"\" srcset=\"https://www.liveryvideo.com/wp-content/uploads/2023/06/Scherm­afbeelding-2023-06-08-om-15.59.42.png 610w, https://www.liveryvideo.com/wp-content/uploads/2023/06/Scherm­afbeelding-2023-06-08-om-15.59.42-300x236.png 300w\" sizes=\"(max-width: 610px) 100vw, 610px\" />\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t<div class=\"elementor-element elementor-element-ab294fb elementor-widget elementor-widget-heading\" data-id=\"ab294fb\" data-element_type=\"widget\" data-widget_type=\"heading.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t<h4 class=\"elementor-heading-title elementor-size-default\">Need help</h4>\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t<div class=\"elementor-element elementor-element-fd881c7 black-text-button elementor-widget elementor-widget-text-editor\" data-id=\"fd881c7\" data-element_type=\"widget\" data-widget_type=\"text-editor.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t\t\t\t\t<p style=\"text-align: center;\"><a href=\"https://www.liveryvideo.com/livery-for-publishers/\" target=\"_blank\" rel=\"noopener\">Learn more</a></p>\t\t\t\t\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t\t</div>\n\t\t</div>\n\t\t\t\t<div class=\"elementor-column elementor-col-25 elementor-inner-column elementor-element elementor-element-eed9a65\" data-id=\"eed9a65\" data-element_type=\"column\">\n\t\t\t<div class=\"elementor-widget-wrap elementor-element-populated\">\n\t\t\t\t\t\t\t\t<div class=\"elementor-element elementor-element-08747bd elementor-widget elementor-widget-image\" data-id=\"08747bd\" data-element_type=\"widget\" data-widget_type=\"image.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t<img decoding=\"async\" width=\"556\" height=\"420\" src=\"https://www.liveryvideo.com/wp-content/uploads/2023/06/Scherm­afbeelding-2023-06-08-om-15.59.54.png\" class=\"attachment-full size-full wp-image-43837\" alt=\"\" srcset=\"https://www.liveryvideo.com/wp-content/uploads/2023/06/Scherm­afbeelding-2023-06-08-om-15.59.54.png 556w, https://www.liveryvideo.com/wp-content/uploads/2023/06/Scherm­afbeelding-2023-06-08-om-15.59.54-300x227.png 300w\" sizes=\"(max-width: 556px) 100vw, 556px\" />\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t<div class=\"elementor-element elementor-element-0062ace elementor-widget elementor-widget-heading\" data-id=\"0062ace\" data-element_type=\"widget\" data-widget_type=\"heading.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t<h4 class=\"elementor-heading-title elementor-size-default\">prototype</h4>\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t<div class=\"elementor-element elementor-element-cb9101c black-text-button elementor-widget elementor-widget-text-editor\" data-id=\"cb9101c\" data-element_type=\"widget\" data-widget_type=\"text-editor.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t\t\t\t\t<p style=\"text-align: center;\"><a href=\"https://www.liveryvideo.com/livery-for-publishers/\" target=\"_blank\" rel=\"noopener\">Learn more</a></p>\t\t\t\t\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t\t</div>\n\t\t</div>\n\t\t\t\t\t\t\t</div>\n\t\t</section>\n\t\t\t\t\t</div>\n\t\t</div>\n\t\t\t\t\t\t\t</div>\n\t\t</section>\n\t\t\t\t<section class=\"elementor-section elementor-top-section elementor-element elementor-element-2f3b977 elementor-section-boxed elementor-section-height-default elementor-section-height-default\" data-id=\"2f3b977\" data-element_type=\"section\" data-settings=\"{&quot;background_background&quot;:&quot;classic&quot;}\">\n\t\t\t\t\t\t<div class=\"elementor-container elementor-column-gap-default\">\n\t\t\t\t\t<div class=\"elementor-column elementor-col-100 elementor-top-column elementor-element elementor-element-46032e4\" data-id=\"46032e4\" data-element_type=\"column\">\n\t\t\t<div class=\"elementor-widget-wrap elementor-element-populated\">\n\t\t\t\t\t\t\t\t<div class=\"elementor-element elementor-element-192d407 elementor-widget elementor-widget-heading\" data-id=\"192d407\" data-element_type=\"widget\" data-widget_type=\"heading.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t<h2 class=\"elementor-heading-title elementor-size-default\">Experience Livery</h2>\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t<div class=\"elementor-element elementor-element-7f6d202 elementor-widget elementor-widget-heading\" data-id=\"7f6d202\" data-element_type=\"widget\" data-widget_type=\"heading.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t<h2 class=\"elementor-heading-title elementor-size-default\">Schedule a free demo</h2>\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t<div class=\"elementor-element elementor-element-64bea2b elementor-widget elementor-widget-text-editor\" data-id=\"64bea2b\" data-element_type=\"widget\" data-widget_type=\"text-editor.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t\t\t\t\t<p>We offer a free 20-minute live demo to help you fully immerse yourself in the Livery experience. Select a date or click here to learn a bit more first.</p>\t\t\t\t\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t<div class=\"elementor-element elementor-element-89e29f2 elementor-align-center elementor-mobile-align-center elementor-widget elementor-widget-button\" data-id=\"89e29f2\" data-element_type=\"widget\" id=\"gradient-knop\" data-widget_type=\"button.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t\t\t<div class=\"elementor-button-wrapper\">\n\t\t\t<a href=\"https://liveryvideo.com/get-started/\" class=\"elementor-button-link elementor-button elementor-size-lg\" role=\"button\">\n\t\t\t\t\t\t<span class=\"elementor-button-content-wrapper\">\n\t\t\t\t\t\t<span class=\"elementor-button-text\">Pick a date</span>\n\t\t</span>\n\t\t\t\t\t</a>\n\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t\t</div>\n\t\t</div>\n\t\t\t\t\t\t\t</div>\n\t\t</section>\n\t\t\t\t<section class=\"elementor-section elementor-top-section elementor-element elementor-element-0523029 white-bg-logo elementor-section-boxed elementor-section-height-default elementor-section-height-default\" data-id=\"0523029\" data-element_type=\"section\" data-settings=\"{&quot;background_background&quot;:&quot;classic&quot;}\">\n\t\t\t\t\t\t<div class=\"elementor-container elementor-column-gap-default\">\n\t\t\t\t\t<div class=\"elementor-column elementor-col-100 elementor-top-column elementor-element elementor-element-67e6c08\" data-id=\"67e6c08\" data-element_type=\"column\">\n\t\t\t<div class=\"elementor-widget-wrap elementor-element-populated\">\n\t\t\t\t\t\t\t\t<div class=\"elementor-element elementor-element-b832d3b elementor-widget elementor-widget-heading\" data-id=\"b832d3b\" data-element_type=\"widget\" data-widget_type=\"heading.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t<h2 class=\"elementor-heading-title elementor-size-default\">You're in good company</h2>\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t<section class=\"elementor-section elementor-inner-section elementor-element elementor-element-69c2376 elementor-section-content-middle elementor-hidden-desktop elementor-hidden-tablet elementor-hidden-phone elementor-section-boxed elementor-section-height-default elementor-section-height-default\" data-id=\"69c2376\" data-element_type=\"section\">\n\t\t\t\t\t\t<div class=\"elementor-container elementor-column-gap-default\">\n\t\t\t\t\t<div class=\"elementor-column elementor-col-16 elementor-inner-column elementor-element elementor-element-61f92f6\" data-id=\"61f92f6\" data-element_type=\"column\">\n\t\t\t<div class=\"elementor-widget-wrap elementor-element-populated\">\n\t\t\t\t\t\t\t\t<div class=\"elementor-element elementor-element-a7ffd35 elementor-widget elementor-widget-image\" data-id=\"a7ffd35\" data-element_type=\"widget\" data-widget_type=\"image.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t<img decoding=\"async\" width=\"100\" height=\"36\" src=\"https://www.liveryvideo.com/wp-content/uploads/2021/06/ocs-logo.png\" class=\"attachment-large size-large wp-image-36\" alt=\"\" />\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t\t</div>\n\t\t</div>\n\t\t\t\t<div class=\"elementor-column elementor-col-16 elementor-inner-column elementor-element elementor-element-daef0c3\" data-id=\"daef0c3\" data-element_type=\"column\">\n\t\t\t<div class=\"elementor-widget-wrap elementor-element-populated\">\n\t\t\t\t\t\t\t\t<div class=\"elementor-element elementor-element-7da82a0 elementor-widget elementor-widget-image\" data-id=\"7da82a0\" data-element_type=\"widget\" data-widget_type=\"image.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t<img decoding=\"async\" width=\"122\" height=\"69\" src=\"https://www.liveryvideo.com/wp-content/uploads/2021/06/the-voice-logo.png\" class=\"attachment-large size-large wp-image-37\" alt=\"\" />\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t\t</div>\n\t\t</div>\n\t\t\t\t<div class=\"elementor-column elementor-col-16 elementor-inner-column elementor-element elementor-element-31aa892\" data-id=\"31aa892\" data-element_type=\"column\">\n\t\t\t<div class=\"elementor-widget-wrap elementor-element-populated\">\n\t\t\t\t\t\t\t\t<div class=\"elementor-element elementor-element-c6716b1 elementor-widget elementor-widget-image\" data-id=\"c6716b1\" data-element_type=\"widget\" data-widget_type=\"image.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t<img decoding=\"async\" width=\"95\" height=\"94\" src=\"https://www.liveryvideo.com/wp-content/uploads/2021/06/ea-sports-logo.png\" class=\"attachment-large size-large wp-image-38\" alt=\"\" />\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t\t</div>\n\t\t</div>\n\t\t\t\t<div class=\"elementor-column elementor-col-16 elementor-inner-column elementor-element elementor-element-57d41f4\" data-id=\"57d41f4\" data-element_type=\"column\">\n\t\t\t<div class=\"elementor-widget-wrap elementor-element-populated\">\n\t\t\t\t\t\t\t\t<div class=\"elementor-element elementor-element-1615f30 elementor-widget elementor-widget-image\" data-id=\"1615f30\" data-element_type=\"widget\" data-widget_type=\"image.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t<img decoding=\"async\" width=\"83\" height=\"75\" src=\"https://www.liveryvideo.com/wp-content/uploads/2021/06/lift-logo.png\" class=\"attachment-large size-large wp-image-39\" alt=\"\" />\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t\t</div>\n\t\t</div>\n\t\t\t\t<div class=\"elementor-column elementor-col-16 elementor-inner-column elementor-element elementor-element-fb4e917\" data-id=\"fb4e917\" data-element_type=\"column\">\n\t\t\t<div class=\"elementor-widget-wrap elementor-element-populated\">\n\t\t\t\t\t\t\t\t<div class=\"elementor-element elementor-element-8bbfaec elementor-widget elementor-widget-image\" data-id=\"8bbfaec\" data-element_type=\"widget\" data-widget_type=\"image.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t<img decoding=\"async\" width=\"211\" height=\"50\" src=\"https://www.liveryvideo.com/wp-content/uploads/2021/06/hepsiburada-logo.png\" class=\"attachment-large size-large wp-image-40\" alt=\"\" />\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t\t</div>\n\t\t</div>\n\t\t\t\t<div class=\"elementor-column elementor-col-16 elementor-inner-column elementor-element elementor-element-c7fcad6\" data-id=\"c7fcad6\" data-element_type=\"column\">\n\t\t\t<div class=\"elementor-widget-wrap elementor-element-populated\">\n\t\t\t\t\t\t\t\t<div class=\"elementor-element elementor-element-60a08c5 elementor-widget elementor-widget-image\" data-id=\"60a08c5\" data-element_type=\"widget\" data-widget_type=\"image.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t<img decoding=\"async\" width=\"116\" height=\"54\" src=\"https://www.liveryvideo.com/wp-content/uploads/2021/06/rtl-logo.png\" class=\"attachment-large size-large wp-image-41\" alt=\"\" />\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t\t</div>\n\t\t</div>\n\t\t\t\t\t\t\t</div>\n\t\t</section>\n\t\t\t\t<div class=\"elementor-element elementor-element-a8e6001 company-slider  elementor-arrows-position-inside elementor-widget elementor-widget-image-carousel\" data-id=\"a8e6001\" data-element_type=\"widget\" data-settings=\"{&quot;slides_to_show&quot;:&quot;5&quot;,&quot;pause_on_hover&quot;:&quot;no&quot;,&quot;pause_on_interaction&quot;:&quot;no&quot;,&quot;autoplay_speed&quot;:2000,&quot;navigation&quot;:&quot;arrows&quot;,&quot;autoplay&quot;:&quot;yes&quot;,&quot;infinite&quot;:&quot;yes&quot;,&quot;speed&quot;:500}\" data-widget_type=\"image-carousel.default\">\n\t\t\t\t<div class=\"elementor-widget-container\">\n\t\t\t\t\t<div class=\"elementor-image-carousel-wrapper swiper-container\" dir=\"ltr\">\n\t\t\t<div class=\"elementor-image-carousel swiper-wrapper\">\n\t\t\t\t\t\t\t\t<div class=\"swiper-slide\"><figure class=\"swiper-slide-inner\"><img decoding=\"async\" class=\"swiper-slide-image\" src=\"https://www.liveryvideo.com/wp-content/uploads/2022/08/vodafone.svg\" alt=\"vodafone\" /></figure></div><div class=\"swiper-slide\"><figure class=\"swiper-slide-inner\"><img decoding=\"async\" class=\"swiper-slide-image\" src=\"https://www.liveryvideo.com/wp-content/uploads/2022/08/horecava.svg\" alt=\"horecava\" /></figure></div><div class=\"swiper-slide\"><figure class=\"swiper-slide-inner\"><img decoding=\"async\" class=\"swiper-slide-image\" src=\"https://www.liveryvideo.com/wp-content/uploads/2022/08/kviz.svg\" alt=\"kviz\" /></figure></div><div class=\"swiper-slide\"><figure class=\"swiper-slide-inner\"><img decoding=\"async\" class=\"swiper-slide-image\" src=\"https://www.liveryvideo.com/wp-content/uploads/2022/08/hepsiburada.svg\" alt=\"hepsiburada\" /></figure></div><div class=\"swiper-slide\"><figure class=\"swiper-slide-inner\"><img decoding=\"async\" class=\"swiper-slide-image\" src=\"https://www.liveryvideo.com/wp-content/uploads/2022/08/akamai.svg\" alt=\"akamai\" /></figure></div><div class=\"swiper-slide\"><figure class=\"swiper-slide-inner\"><img decoding=\"async\" class=\"swiper-slide-image\" src=\"https://www.liveryvideo.com/wp-content/uploads/2022/08/nestle.svg\" alt=\"nestle\" /></figure></div><div class=\"swiper-slide\"><figure class=\"swiper-slide-inner\"><img decoding=\"async\" class=\"swiper-slide-image\" src=\"https://www.liveryvideo.com/wp-content/uploads/2022/08/tasting-game.svg\" alt=\"tasting game\" /></figure></div><div class=\"swiper-slide\"><figure class=\"swiper-slide-inner\"><img decoding=\"async\" class=\"swiper-slide-image\" src=\"https://www.liveryvideo.com/wp-content/uploads/2022/08/vitens.svg\" alt=\"vitens\" /></figure></div><div class=\"swiper-slide\"><figure class=\"swiper-slide-inner\"><img decoding=\"async\" class=\"swiper-slide-image\" src=\"https://www.liveryvideo.com/wp-content/uploads/2022/08/nationale-nederlanden.svg\" alt=\"nationale nederlanden\" /></figure></div><div class=\"swiper-slide\"><figure class=\"swiper-slide-inner\"><img decoding=\"async\" class=\"swiper-slide-image\" src=\"https://www.liveryvideo.com/wp-content/uploads/2022/08/exmachina.svg\" alt=\"exmachina\" /></figure></div><div class=\"swiper-slide\"><figure class=\"swiper-slide-inner\"><img decoding=\"async\" class=\"swiper-slide-image\" src=\"https://www.liveryvideo.com/wp-content/uploads/2022/08/effenaar.svg\" alt=\"effenaar\" /></figure></div>\t\t\t</div>\n\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t<div class=\"elementor-swiper-button elementor-swiper-button-prev\" role=\"button\" tabindex=\"0\">\n\t\t\t\t\t\t<i aria-hidden=\"true\" class=\"eicon-chevron-left\"></i>\t\t\t\t\t\t<span class=\"elementor-screen-only\">Previous image</span>\n\t\t\t\t\t</div>\n\t\t\t\t\t<div class=\"elementor-swiper-button elementor-swiper-button-next\" role=\"button\" tabindex=\"0\">\n\t\t\t\t\t\t<i aria-hidden=\"true\" class=\"eicon-chevron-right\"></i>\t\t\t\t\t\t<span class=\"elementor-screen-only\">Next image</span>\n\t\t\t\t\t</div>\n\t\t\t\t\t\t\t\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t</div>\n\t\t\t\t\t</div>\n\t\t</div>\n\t\t\t\t\t\t\t</div>\n\t\t</section>\n\t\t\t\t\t\t\t</div>\n\t\t",
      "protected": false
    },
    "excerpt": {
      "rendered": "<p>Livery Interactive video cloud Interactive live streaming solution that powers your live experiences Enjoy worry-free low latency, synchronized, and interactive video without breaking the bank. We created Livery to be the most versatile, affordable, and powerful way to engage your audience with live video, sound, and interactivity. We are here to maximize your livestream results. [&hellip;]</p>\n",
      "protected": false
    },
    "author": 9,
    "featured_media": 0,
    "parent": 0,
```

De afbeelding toont de JSON-respons van de WordPress REST API voor het ophalen van alle content. Het bevat de titel, inhoud, auteur, datum, categorieën, tags en andere relevante informatie van elk bericht. Deze gegevens kunnen worden gebruikt om de inhoud van de ReactJS-app te vullen en weer te geven.

## Oplossing

```php
<?php
add_action(
	'rest_api_init',
	function () {

		if ( ! function_exists( 'use_block_editor_for_post_type' ) ) {
			require ABSPATH . 'wp-admin/includes/post.php';
		}

		// Surface all Gutenberg blocks in the WordPress REST API
		$post_types = get_post_types_by_support( [ 'editor' ] );
		foreach ( $post_types as $post_type ) {
			if ( use_block_editor_for_post_type( $post_type ) ) {
				register_rest_field(
					$post_type,
					'blocks',
					[
						'get_callback' => function ( array $post ) {
							return parse_blocks( $post['content']['raw'] );
						},
					]
				);
			}
		}
	}
);
```

Deze code is een functie die wordt uitgevoerd wanneer de WordPress REST API wordt geïnitialiseerd. Het doel van deze functie is om ervoor te zorgen dat alle Gutenberg-blokken beschikbaar zijn via de WordPress REST API.

Hier is een beschrijving van wat de functie doet:

1. Controle op bestaande functie:
    - De functie `use_block_editor_for_post_type` wordt gecontroleerd om te zien of deze bestaat.
    - Als de functie niet bestaat, wordt het bestand 'post.php' in de 'wp-admin/includes' map geladen. Dit bestand bevat de vereiste functie.
2. Ophalen van ondersteunde posttypes:
    - De ondersteunde posttypes voor de Gutenberg-editor worden opgehaald met behulp van de functie `get_post_types_by_support`.
    - Deze functie retourneert een array van posttypes die de 'editor'-functionaliteit ondersteunen.
3. Registeren van aangepast REST-veld:
    - Voor elk posttype waar de Gutenberg-editor wordt gebruikt, wordt er een aangepast REST-veld geregistreerd.
    - Het aangepaste REST-veld heeft de naam 'blocks'.
    - Het veld heeft een 'get_callback' functie die wordt uitgevoerd wanneer het veld wordt opgehaald.
    - De 'get_callback' functie accepteert een array met de postgegevens en retourneert de verwerkte Gutenberg-blokken van de ruwe inhoud van de post.

Kort samengevat, deze functie zorgt ervoor dat alle Gutenberg-blokken beschikbaar zijn via de WordPress REST API door een aangepast REST-veld met de naam 'blocks' te registreren voor de posttypes die de Gutenberg-editor ondersteunen. Bij het ophalen van het 'blocks'-veld worden de Gutenberg-blokken verwerkt en geretourneerd op basis van de ruwe inhoud van de post.

## Wordpress API na dit funictie toevoegen

```graphql
],
    "tags": [ ],
    "blocks": [
      {
        "blockName": "core/heading",
        "attrs": {
          "textAlign": "center"
        },
        "innerBlocks": [ ],
        "innerHTML": "\n<h2 class=\"wp-block-heading has-text-align-center\">Exploring the Enigmatic Beauty of Stars</h2>\n",
        "innerContent": [
          "\n<h2 class=\"wp-block-heading has-text-align-center\">Exploring the Enigmatic Beauty of Stars</h2>\n"
        ]
      },
      {
        "blockName": null,
        "attrs": [ ],
        "innerBlocks": [ ],
        "innerHTML": "\n\n",
        "innerContent": [
          "\n\n"
        ]
      },
      {
        "blockName": "core/image",
        "attrs": {
          "align": "center",
          "id": 17,
          "sizeSlug": "full",
          "linkDestination": "none"
        },
        "innerBlocks": [ ],
        "innerHTML": "\n<figure class=\"wp-block-image aligncenter size-full\"><img src=\"http://localhost/wordpress/wp-content/uploads/2023/05/game-shows-trivia-card.jpg\" alt=\"\" class=\"wp-image-17\"/></figure>\n",
        "innerContent": [
          "\n<figure class=\"wp-block-image aligncenter size-full\"><img src=\"http://localhost/wordpress/wp-content/uploads/2023/05/game-shows-trivia-card.jpg\" alt=\"\" class=\"wp-image-17\"/></figure>\n"
        ]
      },
      {
        "blockName": null,
        "attrs": [ ],
        "innerBlocks": [ ],
        "innerHTML": "\n\n",
        "innerContent": [
          "\n\n"
        ]
      },
      {
        "blockName": "core/paragraph",
        "attrs": {
          "align": "center"
        },
        "innerBlocks": [ ],
        "innerHTML": "\n<p class=\"has-text-align-center\">Gazing at the night sky, we find ourselves captivated by the twinkling lights that adorn the heavens above. Stars, those distant celestial bodies, have intrigued and fascinated humanity since time immemorial. These luminous objects, scattered across the vast expanse of the universe, hold a wealth of scientific wonders, as well as poetic and cultural significance. In this article, we embark on a journey through the cosmos to unravel the secrets and marvels of stars.</p>\n",
        "innerContent": [
          "\n<p class=\"has-text-align-center\">Gazing at the night sky, we find ourselves captivated by the twinkling lights that adorn the heavens above. Stars, those distant celestial bodies, have intrigued and fascinated humanity since time immemorial. These luminous objects, scattered across the vast expanse of the universe, hold a wealth of scientific wonders, as well as poetic and cultural significance. In this article, we embark on a journey through the cosmos to unravel the secrets and marvels of stars.</p>\n"
        ]
      }
    ],
    "_links": {
      "self": [
        {
          "href": "http://localhost/wordpress/wp-json/wp/v2/posts/15"
        }
      ],
      "collection": [
        {
          "href": "http://localhost/wordpress/wp-json/wp/v2/posts"
        }
      ],
      "about": [
        {
          "href": "http://localhost/wordpress/wp-json/wp/v2/types/post"
        }
      ],
      "author": [
        {
          "embeddable": true,
          "href": "http://localhost/wordpress/wp-json/wp/v2/users/1"
        }
      ],
      "replies": [
        {
          "embeddable": true,
          "href": "http://localhost/wordpress/wp-json/wp/v2/comments?post=15"
        }
      ],
      "version-history": [
        {
          "count": 2,
          "href": "http://localhost/wordpress/wp-json/wp/v2/posts/15/revisions"
        }
      ],
      "predecessor-version": [
        {
          "id": 19,
          "href": "http://localhost/wordpress/wp-json/wp/v2/posts/15/revisions/19"
        }
      ],
      "wp:attachment": [
        {
          "href": "http://localhost/wordpress/wp-json/wp/v2/media?parent=15"
        }
      ],
      "wp:term": [
        {
          "taxonomy": "category",
          "embeddable": true,
          "href": "http://localhost/wordpress/wp-json/wp/v2/categories?post=15"
        },
        {
          "taxonomy": "post_tag",
          "embeddable": true,
          "href": "http://localhost/wordpress/wp-json/wp/v2/tags?post=15"
        }
      ],
      "curies": [
        {
          "name": "wp",
          "href": "https://api.w.org/{rel}",
          "templated": true
        }
      ]
    }
  },
  {
    "id": 5,
    "date": "2023-05-11T14:56:27",
    "date_gmt": "2023-05-11T14:56:27",
    "guid": {
      "rendered": "http://localhost/wordpress/?p=5"
    },
    "modified": "2023-05-16T21:30:04",
    "modified_gmt": "2023-05-16T21:30:04",
    "slug": "earth",
    "status": "publish",
    "type": "post",
    "link": "http://localhost/wordpress/earth/",
    "title": {
      "rendered": "Mountain"
    },
    "content": {
      "rendered": "\n<h2 class=\"wp-block-heading has-text-align-center\">Exploring the Enchanting World of Mountains</h2>\n\n\n<div class=\"wp-block-image\">\n<figure class=\"aligncenter size-full is-resized\"><img decoding=\"async\" loading=\"lazy\" src=\"http://localhost/wordpress/wp-content/uploads/2023/05/Photographing-mountains-in-spring-1200x800-3.jpg\" alt=\"\" class=\"wp-image-38\" width=\"890\" height=\"593\"/></figure></div>\n\n<div class=\"wp-block-image\">\n<figure class=\"aligncenter size-full is-resized\"><img decoding=\"async\" loading=\"lazy\" src=\"http://localhost/wordpress/wp-content/uploads/2023/05/mt-everest-1.webp\" alt=\"\" class=\"wp-image-36\" width=\"886\" height=\"609\"/></figure></div>\n\n\n<p class=\"has-text-align-center\">Mountains, with their majestic presence and profound influence, are more than mere geological formations. They embody the Earth&#8217;s resilience, the beauty of nature, and the harmony between land, water, and life. From their geological origins and ecological diversity to their cultural and spiritual significance, mountains hold a special place in the human experience. So, whether we admire them from afar, embark on daring expeditions, or seek solace in their serene presence, mountains continue to enchant and inspire us, reminding us of the power and wonder of our planet.</p>\n",
      "protected": false
    },
    "excerpt": {
      "rendered": "<p>Exploring the Enchanting World of Mountains Mountains, with their majestic presence and profound influence, are more than mere geological formations. They embody the Earth&#8217;s resilience, the beauty of nature, and the harmony between land, water, and life. From their geological origins and ecological diversity to their cultural and spiritual significance, mountains hold a special place [&hellip;]</p>\n",
      "protected": false
    },
    "author": 1,
    "featured_media": 0,
    "comment_status": "open",
    "ping_status": "open",
    "sticky": false,
    "template": "",
    "format": "standard",
    "meta": [ ],
    "categories": [
      1
    ],
    "tags": [ ],
    "blocks": [
      {
        "blockName": "core/heading",
        "attrs": {
          "textAlign": "center"
        },
        "innerBlocks": [ ],
        "innerHTML": "\n<h2 class=\"wp-block-heading has-text-align-center\">Exploring the Enchanting World of Mountains</h2>\n",
        "innerContent": [
          "\n<h2 class=\"wp-block-heading has-text-align-center\">Exploring the Enchanting World of Mountains</h2>\n"
        ]
      },
      {
        "blockName": null,
        "attrs": [ ],
        "innerBlocks": [ ],
        "innerHTML": "\n\n",
        "innerContent": [
          "\n\n"
        ]
      },
      {
        "blockName": "core/image",
        "attrs": {
          "align": "center",
          "id": 38,
          "width": 890,
          "height": 593,
          "sizeSlug": "full",
          "linkDestination": "none"
        },
        "innerBlocks": [ ],
        "innerHTML": "\n<figure class=\"wp-block-image aligncenter size-full is-resized\"><img src=\"http://localhost/wordpress/wp-content/uploads/2023/05/Photographing-mountains-in-spring-1200x800-3.jpg\" alt=\"\" class=\"wp-image-38\" width=\"890\" height=\"593\"/></figure>\n",
        "innerContent": [
          "\n<figure class=\"wp-block-image aligncenter size-full is-resized\"><img src=\"http://localhost/wordpress/wp-content/uploads/2023/05/Photographing-mountains-in-spring-1200x800-3.jpg\" alt=\"\" class=\"wp-image-38\" width=\"890\" height=\"593\"/></figure>\n"
        ]
      },
      {
        "blockName": null,
        "attrs": [ ],
        "innerBlocks": [ ],
        "innerHTML": "\n\n",
        "innerContent": [
          "\n\n"
        ]
      },
      {
        "blockName": "core/image",
        "attrs": {
          "align": "center",
          "id": 36,
          "width": 886,
          "height": 609,
          "sizeSlug": "full",
          "linkDestination": "none"
        },
        "innerBlocks": [ ],
        "innerHTML": "\n<figure class=\"wp-block-image aligncenter size-full is-resized\"><img src=\"http://localhost/wordpress/wp-content/uploads/2023/05/mt-everest-1.webp\" alt=\"\" class=\"wp-image-36\" width=\"886\" height=\"609\"/></figure>\n",
        "innerContent": [
          "\n<figure class=\"wp-block-image aligncenter size-full is-resized\"><img src=\"http://localhost/wordpress/wp-content/uploads/2023/05/mt-everest-1.webp\" alt=\"\" class=\"wp-image-36\" width=\"886\" height=\"609\"/></figure>\n"
        ]
      },
      {
        "blockName": null,
        "attrs": [ ],
        "innerBlocks": [ ],
        "innerHTML": "\n\n",
        "innerContent": [
          "\n\n"
        ]
      },
      {
        "blockName": "core/paragraph",
        "attrs": {
          "align": "center"
        },
        "innerBlocks": [ ],
        "innerHTML": "\n<p class=\"has-text-align-center\">Mountains, with their majestic presence and profound influence, are more than mere geological formations. They embody the Earth's resilience, the beauty of nature, and the harmony between land, water, and life. From their geological origins and ecological diversity to their cultural and spiritual significance, mountains hold a special place in the human experience. So, whether we admire them from afar, embark on daring expeditions, or seek solace in their serene presence, mountains continue to enchant and inspire us, reminding us of the power and wonder of our planet.</p>\n",
        "innerContent": [
          "\n<p class=\"has-text-align-center\">Mountains, with their majestic presence and profound influence, are more than mere geological formations. They embody the Earth's resilience, the beauty of nature, and the harmony between land, water, and life. From their geological origins and ecological diversity to their cultural and spiritual significance, mountains hold a special place in the human experience. So, whether we admire them from afar, embark on daring expeditions, or seek solace in their serene presence, mountains continue to enchant and inspire us, reminding us of the power and wonder of our planet.</p>\n"
        ]
      }
    ],
```

Deze API-renderingsgegevens kunnen worden gebruikt om de inhoud van de post op een website of applicatie weer te geven, waarbij de blokken worden geïnterpreteerd en omgezet in de juiste weergave-elementen, zoals koppen, alinea's en afbeeldingen. De categorieën en tags kunnen worden gebruikt om de post te categoriseren of te filteren op basis van de toegewezen termen.