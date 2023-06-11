###Onderzoek naar het gebruik van WordPress als CMS met een ReactJS-app waarin de inhoud kan worden aangepast via WordPress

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

![Screenshot 2023-06-11 161025.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/c1407919-7f4b-4c9b-96b4-16ddbe831b7c/Screenshot_2023-06-11_161025.png)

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