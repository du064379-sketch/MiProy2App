<template>
  <ion-page>
    <ion-header :translucent="true">
      <ion-toolbar>
        <ion-buttons slot="start">
          <ion-button class="home-button" router-link="/home" aria-label="Volver a la página principal">
            <ion-icon slot="start" :icon="arrowBackOutline" />
            Inicio
          </ion-button>
        </ion-buttons>
        <ion-title>Libros</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content class="books-content">
      <main class="catalog-page">
        <section class="catalog-hero">
          <div class="hero-copy">
            <p class="eyebrow">BIBLIOTECA ESCOLAR</p>
            <h1>Encuentra tu próxima lectura</h1>
            <p>Explora el catálogo y descubre la información de cada libro.</p>
          </div>
          <div class="hero-icon" aria-hidden="true">
            <ion-icon :icon="libraryOutline" />
          </div>
        </section>

        <section class="catalog-section" aria-labelledby="catalog-title">
          <div class="section-heading">
            <div>
              <p class="eyebrow">CATÁLOGO</p>
              <h2 id="catalog-title">Libros disponibles</h2>
              <p class="result-count">
                {{ filteredBooks.length }}
                {{ filteredBooks.length === 1 ? 'libro encontrado' : 'libros encontrados' }}
              </p>
            </div>
            <span class="catalog-total">
              <ion-icon :icon="bookOutline" aria-hidden="true" />
              {{ books.length }} títulos
            </span>
          </div>

          <div class="search-panel">
            <div class="filter-grid">
              <label class="filter-field" for="book-title-search">
                <span>Título del libro</span>
                <div class="search-field">
                  <ion-icon :icon="searchOutline" aria-hidden="true" />
                  <input
                    id="book-title-search"
                    v-model="titleQuery"
                    type="search"
                    placeholder="Ej. Don Quijote"
                    autocomplete="off"
                  />
                </div>
              </label>
              <label class="filter-field" for="book-author-search">
                <span>Autor</span>
                <div class="search-field">
                  <ion-icon :icon="personOutline" aria-hidden="true" />
                  <input
                    id="book-author-search"
                    v-model="authorQuery"
                    type="search"
                    placeholder="Ej. Miguel de Cervantes"
                    autocomplete="off"
                  />
                </div>
              </label>
              <label class="filter-field" for="book-year-search">
                <span>Año de publicación</span>
                <div class="search-field">
                  <ion-icon :icon="calendarOutline" aria-hidden="true" />
                  <input
                    id="book-year-search"
                    v-model="yearQuery"
                    type="search"
                    inputmode="numeric"
                    placeholder="Ej. 1605"
                    autocomplete="off"
                  />
                </div>
              </label>
            </div>

            <div class="category-filter">
              <span class="search-label">Categoría</span>
              <div class="category-list" aria-label="Filtrar por categoría">
                <button
                  v-for="category in categories"
                  :key="category"
                  class="category-chip"
                  :class="{ 'category-chip-active': selectedCategory === category }"
                  type="button"
                  :aria-pressed="selectedCategory === category"
                  @click="selectedCategory = category"
                >
                  {{ category }}
                </button>
              </div>
            </div>
          </div>

          <div v-if="filteredBooks.length" class="book-grid">
            <article v-for="book in filteredBooks" :key="book.id" class="book-card">
              <div class="book-cover" :class="`cover-${book.cover}`" aria-hidden="true">
                <ion-icon :icon="bookOutline" />
                <span>LECTURAS</span>
              </div>
              <div class="book-card-content">
                <span class="book-category">{{ book.category }}</span>
                <h3>{{ book.title }}</h3>
                <p class="book-author">{{ book.author }}</p>
                <p class="book-story-preview">{{ book.description }}</p>
                <div class="book-meta">
                  <span>{{ book.year }}</span>
                  <span>{{ book.pages }} páginas</span>
                </div>
                <ion-button class="read-button" @click="showDetails(book)">
                  Leer
                  <ion-icon slot="end" :icon="arrowForwardOutline" />
                </ion-button>
              </div>
            </article>
          </div>

          <div v-else class="empty-state">
            <div class="empty-icon"><ion-icon :icon="searchOutline" /></div>
            <h3>No encontramos ese libro</h3>
            <p>Prueba con otro título, autor o categoría.</p>
            <ion-button class="reset-button" fill="outline" @click="clearFilters"> Ver todo el catálogo </ion-button>
          </div>
        </section>
      </main>

      <ion-modal :is-open="isDetailsOpen" class="book-modal" @didDismiss="closeDetails">
        <ion-content v-if="selectedBook" class="detail-content">
          <div v-if="!isReading" class="detail-panel">
            <ion-button
              class="close-button"
              fill="clear"
              aria-label="Cerrar información del libro"
              @click="closeDetails"
            >
              <ion-icon :icon="closeOutline" />
            </ion-button>

            <div class="detail-cover" :class="`cover-${selectedBook.cover}`" aria-hidden="true">
              <span class="cover-ornament">✦</span>
              <ion-icon :icon="bookOutline" />
              <span class="cover-edition">BIBLIOTECA ESCOLAR</span>
              <strong>{{ selectedBook.title }}</strong>
              <span class="cover-author">{{ selectedBook.author }}</span>
            </div>

            <div class="detail-info">
              <span class="book-category">{{ selectedBook.category }}</span>
              <h2>{{ selectedBook.title }}</h2>
              <p class="detail-author">Por {{ selectedBook.author }}</p>
              <section class="story-section" aria-labelledby="book-story-title">
                <h3 id="book-story-title">
                  <ion-icon :icon="libraryOutline" aria-hidden="true" />
                  Historia del libro
                </h3>
                <p class="detail-description">{{ selectedBook.description }}</p>
              </section>

              <dl class="detail-facts">
                <div>
                  <dt>Año de publicación</dt>
                  <dd>{{ selectedBook.year }}</dd>
                </div>
                <div>
                  <dt>Extensión</dt>
                  <dd>{{ selectedBook.pages }} páginas</dd>
                </div>
                <div>
                  <dt>Categoría</dt>
                  <dd>{{ selectedBook.category }}</dd>
                </div>
              </dl>

              <ion-button class="summary-button" fill="outline" expand="block" @click="startReading">
                <ion-icon slot="start" :icon="bookOutline" />
                Leer resumen por capítulos
              </ion-button>
              <ion-button
                class="full-book-button"
                expand="block"
                :href="selectedBook.fullTextUrl"
                target="_blank"
                rel="noopener noreferrer"
              >
                <ion-icon slot="start" :icon="openOutline" />
                Leer obra completa
              </ion-button>
              <p class="full-book-source">
                Texto íntegro en {{ selectedBook.fullTextSource }} · {{ selectedBook.fullTextLanguage }}
              </p>
            </div>
          </div>

          <section v-else class="reader-panel" aria-labelledby="reader-title">
            <ion-button class="close-button" fill="clear" aria-label="Cerrar lector" @click="closeDetails">
              <ion-icon :icon="closeOutline" />
            </ion-button>

            <header class="reader-heading">
              <p class="eyebrow"><ion-icon :icon="bookOutline" /> LECTURA · {{ selectedBook.title }}</p>
              <h2 id="reader-title">Edición de lectura</h2>
              <p>Resumen en páginas por capítulo. Abre la obra completa desde la ficha del libro.</p>
            </header>

            <nav class="reader-toc" aria-label="Índice de capítulos">
              <span class="toc-label">Índice</span>
              <button
                v-for="(chapter, index) in selectedBook.chapters"
                :key="chapter.title"
                class="toc-chapter"
                :class="{ 'toc-chapter-active': currentChapterIndex === index }"
                type="button"
                :aria-current="currentChapterIndex === index ? 'location' : undefined"
                @click="currentChapterIndex = index"
              >
                {{ index + 1 }}. {{ chapter.title }}
              </button>
            </nav>

            <article class="book-page">
              <div class="book-page-top">
                <span>CAPÍTULO {{ currentChapterIndex + 1 }}</span>
                <span>PÁGINA {{ currentChapterIndex + 1 }}</span>
              </div>
              <div class="book-page-rule"></div>
              <h3>{{ selectedBook.chapters[currentChapterIndex].title }}</h3>
              <p class="chapter-text">{{ selectedBook.chapters[currentChapterIndex].content }}</p>
              <div class="book-page-bottom">
                <span>{{ selectedBook.title }}</span>
                <span>{{ currentChapterIndex + 1 }}</span>
              </div>
            </article>

            <p class="reader-content-note">
              Este lector presenta un resumen. La obra completa está disponible en
              {{ selectedBook.fullTextSource }}.
            </p>

            <div class="reader-navigation">
              <ion-button
                class="chapter-nav-button"
                fill="outline"
                :disabled="currentChapterIndex === 0"
                @click="previousChapter"
              >
                <ion-icon slot="start" :icon="arrowBackOutline" />
                Anterior
              </ion-button>
              <span class="reader-page-count">
                Página {{ currentChapterIndex + 1 }} de {{ selectedBook.chapters.length }}
              </span>
              <ion-button
                v-if="currentChapterIndex < selectedBook.chapters.length - 1"
                class="done-button next-button"
                @click="nextChapter"
              >
                Siguiente
                <ion-icon slot="end" :icon="arrowForwardOutline" />
              </ion-button>
              <ion-button v-else class="done-button next-button" @click="closeDetails">
                Terminar
                <ion-icon slot="end" :icon="checkmarkOutline" />
              </ion-button>
            </div>
          </section>
        </ion-content>
      </ion-modal>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { computed, ref } from 'vue';
import {
  IonButton,
  IonButtons,
  IonContent,
  IonHeader,
  IonIcon,
  IonModal,
  IonPage,
  IonTitle,
  IonToolbar,
} from '@ionic/vue';
import {
  arrowBackOutline,
  arrowForwardOutline,
  bookOutline,
  calendarOutline,
  checkmarkOutline,
  closeOutline,
  libraryOutline,
  openOutline,
  personOutline,
  searchOutline,
} from 'ionicons/icons';

defineOptions({ name: 'BooksCatalog' });

interface Book {
  id: number;
  title: string;
  author: string;
  category: string;
  year: number;
  pages: number;
  description: string;
  cover: string;
  chapters: { title: string; content: string }[];
  fullTextUrl: string;
  fullTextSource: string;
  fullTextLanguage: string;
}

const books: Book[] = [
  {
    id: 1,
    title: 'Don Quijote de la Mancha',
    author: 'Miguel de Cervantes',
    category: 'Aventura',
    year: 1605,
    pages: 863,
    description:
      'Convencido de que los libros de caballería cuentan hechos reales, Alonso Quijano adopta el nombre de don Quijote y sale a buscar aventuras. Junto a Sancho Panza, su práctico escudero, confunde molinos con gigantes y ventas con castillos. Sus viajes mezclan humor y tristeza mientras ambos amigos transforman la manera de ver el mundo del otro.',
    cover: 'forest',
    fullTextUrl: 'https://www.gutenberg.org/ebooks/2000',
    fullTextSource: 'Project Gutenberg',
    fullTextLanguage: 'español',
    chapters: [
      {
        title: 'El caballero de la Mancha',
        content:
          'Alonso Quijano pasa tantos días leyendo relatos de caballería que decide convertirse en caballero andante. Se pone el nombre de don Quijote, prepara a su viejo caballo Rocinante y sale en busca de aventuras, convencido de que debe proteger a los débiles.',
      },
      {
        title: 'Un escudero y muchos caminos',
        content:
          'Don Quijote convence a su vecino Sancho Panza para que lo acompañe con la promesa de gobernar una ínsula. Juntos recorren caminos y pueblos: el caballero interpreta el mundo como una aventura, mientras Sancho intenta mantener los pies en la tierra.',
      },
      {
        title: 'Gigantes, ventas y enredos',
        content:
          'La imaginación de don Quijote transforma molinos en gigantes y ventas humildes en castillos. Sus buenas intenciones provocan situaciones cómicas y complicadas, y Sancho termina ayudándolo a salir de más de un apuro. En sus viajes, ambos comienzan a comprenderse mejor.',
      },
      {
        title: 'El regreso y la despedida',
        content:
          'Después de nuevas pruebas y encuentros, don Quijote vuelve a su aldea. Recupera la lucidez y deja atrás sus aventuras de caballero. Sancho, que ha compartido con él los caminos y los sueños, permanece a su lado mientras su amigo se despide de la vida.',
      },
    ],
  },
  {
    id: 2,
    title: 'Orgullo y prejuicio',
    author: 'Jane Austen',
    category: 'Novela',
    year: 1813,
    pages: 432,
    description:
      'Elizabeth Bennet conoce al orgulloso señor Darcy en una reunión social y enseguida desconfía de él. Entre visitas, malentendidos y decisiones familiares, ambos descubren que sus primeras impresiones no cuentan toda la verdad. Para acercarse deberán reconocer sus errores y superar las expectativas de su época.',
    cover: 'sage',
    fullTextUrl: 'https://es.wikisource.org/wiki/Orgullo_y_prejuicio',
    fullTextSource: 'Wikisource',
    fullTextLanguage: 'español',
    chapters: [
      {
        title: 'Nuevos vecinos',
        content:
          'La llegada del señor Bingley y su amigo Darcy despierta el interés de la comunidad. Jane Bennet simpatiza con Bingley, mientras Elizabeth encuentra a Darcy distante y orgulloso. Sus primeras impresiones marcarán la relación entre ambos.',
      },
      {
        title: 'Orgullo y primeras impresiones',
        content:
          'Entre bailes, visitas y conversaciones, Elizabeth escucha versiones contradictorias sobre Darcy y empieza a juzgarlo con dureza. Darcy, por su parte, admira la inteligencia de Elizabeth aunque le cuesta demostrarlo. Los malentendidos crecen cuando Bingley se marcha inesperadamente.',
      },
      {
        title: 'Una propuesta inesperada',
        content:
          'Darcy declara sus sentimientos, pero su propuesta ofende a Elizabeth por la manera en que habla de su familia y de Jane. Ella lo rechaza y le reprocha sus prejuicios. Más tarde, una carta de Darcy revela detalles que la obligan a revisar lo que creía saber.',
      },
      {
        title: 'Verdades y reconciliación',
        content:
          'Elizabeth conoce mejor las acciones de Darcy y comprende que su orgullo también la llevó a equivocarse. Cuando una crisis amenaza la reputación de su familia, Darcy ayuda discretamente. Ambos reconocen sus errores y pueden iniciar una relación basada en el respeto.',
      },
    ],
  },
  {
    id: 3,
    title: 'Frankenstein',
    author: 'Mary Shelley',
    category: 'Ciencia ficción',
    year: 1818,
    pages: 280,
    description:
      'El estudiante Victor Frankenstein logra dar vida a una criatura, pero, horrorizado por su aspecto, la abandona. Rechazada por las personas a las que intenta acercarse, la criatura busca a su creador y le pide compañía. Su enfrentamiento plantea preguntas sobre la responsabilidad, la soledad y las consecuencias de jugar a ser creador.',
    cover: 'night',
    fullTextUrl: 'https://www.gutenberg.org/ebooks/84',
    fullTextSource: 'Project Gutenberg',
    fullTextLanguage: 'inglés',
    chapters: [
      {
        title: 'El sueño de Victor',
        content:
          'Durante sus estudios, Victor Frankenstein se obsesiona con descubrir el secreto de la vida. Tras años de trabajo en soledad, consigue dar vida a una criatura construida por él. Pero al verla moverse, siente miedo y huye, dejando atrás su creación.',
      },
      {
        title: 'La criatura aprende',
        content:
          'Abandonada, la criatura debe descubrir por sí misma cómo conseguir alimento, refugio y compañía. Observa a una familia desde las sombras y aprende su idioma y sus afectos. Cuando intenta acercarse a otras personas, estas reaccionan con temor y la rechazan.',
      },
      {
        title: 'El encuentro con su creador',
        content:
          'La criatura encuentra a Victor y le cuenta lo que ha vivido. Le pide que cree para ella una compañera, pues no quiere seguir completamente sola. Victor duda, consciente del peligro, pero acepta con la esperanza de evitar más sufrimiento.',
      },
      {
        title: 'Las consecuencias',
        content:
          'Victor destruye el nuevo proyecto y la criatura, herida por la decisión, promete perseguirlo. El conflicto lleva a ambos lejos de sus hogares y los enfrenta con el dolor que han causado y padecido. La historia termina como una advertencia sobre la responsabilidad y la soledad.',
      },
    ],
  },
  {
    id: 4,
    title: 'Alicia en el país de las maravillas',
    author: 'Lewis Carroll',
    category: 'Fantasía',
    year: 1865,
    pages: 192,
    description:
      'Al seguir a un conejo blanco, Alicia cae en una madriguera que la conduce a un mundo donde las reglas cambian a cada momento. Allí encuentra personajes como el Sombrerero, la Oruga y la Reina de Corazones, y vive encuentros llenos de acertijos y humor absurdo. En cada aventura, Alicia intenta entender quién es y cómo funciona ese lugar extraordinario.',
    cover: 'mint',
    fullTextUrl: 'https://www.gutenberg.org/ebooks/11',
    fullTextSource: 'Project Gutenberg',
    fullTextLanguage: 'inglés',
    chapters: [
      {
        title: 'La madriguera del conejo',
        content:
          'Alicia ve a un conejo blanco que corre mirando su reloj y decide seguirlo. Cae por una madriguera hasta un mundo extraño, donde cambia de tamaño después de probar alimentos y bebidas misteriosos. En busca de una salida, comienza a explorar.',
      },
      {
        title: 'Encuentros imposibles',
        content:
          'En su recorrido, Alicia conversa con una Oruga que la hace pensar sobre su identidad y se encuentra con el Gato de Cheshire, que aparece y desaparece dejando preguntas. Cada personaje le ofrece respuestas desconcertantes y nuevas pistas sobre ese lugar.',
      },
      {
        title: 'La merienda y el jardín',
        content:
          'Alicia asiste a la disparatada merienda del Sombrerero y la Liebre de Marzo, donde el tiempo parece haberse detenido. Después llega al jardín de la Reina de Corazones, una gobernante impaciente que convierte cualquier desacuerdo en un juicio.',
      },
      {
        title: 'El juicio y el despertar',
        content:
          'En un juicio lleno de absurdos, Alicia deja de tener miedo y cuestiona a quienes intentan imponer reglas sin sentido. El mundo fantástico se desvanece y despierta junto a su hermana, preguntándose si todo fue un sueño. La aventura termina con su imaginación todavía despierta.',
      },
    ],
  },
  {
    id: 5,
    title: 'La isla del tesoro',
    author: 'Robert Louis Stevenson',
    category: 'Aventura',
    year: 1883,
    pages: 240,
    description:
      'El joven Jim Hawkins encuentra el mapa de un tesoro y se embarca rumbo a una isla junto con una expedición. A bordo conoce a Long John Silver, un cocinero carismático cuyo verdadero propósito pronto queda en duda. Cuando estalla el motín, Jim debe confiar en su ingenio para sobrevivir y ayudar a sus compañeros.',
    cover: 'gold',
    fullTextUrl: 'https://es.wikisource.org/wiki/La_isla_del_tesoro_(Manuel_Caballero)',
    fullTextSource: 'Wikisource',
    fullTextLanguage: 'español',
    chapters: [
      {
        title: 'El mapa misterioso',
        content:
          'Jim Hawkins vive en la posada de su familia cuando llega un marinero que guarda un secreto. Tras una serie de sucesos, Jim encuentra entre sus pertenencias un mapa que señala el lugar de un tesoro. El doctor Livesey y el caballero Trelawney organizan una expedición.',
      },
      {
        title: 'Rumbo a la isla',
        content:
          'La tripulación zarpa en la Hispaniola. Jim conoce al cocinero Long John Silver, quien parece amable y servicial. Escondido en un barril de manzanas, Jim escucha una conversación que revela que algunos marineros planean apoderarse del barco y del tesoro.',
      },
      {
        title: 'El motín',
        content:
          'Al llegar a la isla, los planes de los piratas salen a la luz y los viajeros se dividen. Jim se aventura por su cuenta y conoce a Ben Gunn, un hombre abandonado allí desde hace años. Con valor, Jim ayuda a sus amigos a resistir el motín y proteger el barco.',
      },
      {
        title: 'El tesoro y el regreso',
        content:
          'Los bandos se enfrentan mientras buscan el lugar marcado en el mapa. Gracias a la ayuda de Ben Gunn, los amigos de Jim encuentran el tesoro antes que los piratas. La Hispaniola emprende el regreso, aunque Jim conserva el recuerdo inquietante de la isla.',
      },
    ],
  },
  {
    id: 6,
    title: 'Las aventuras de Sherlock Holmes',
    author: 'Arthur Conan Doyle',
    category: 'Misterio',
    year: 1892,
    pages: 307,
    description:
      'En estos relatos, el doctor Watson acompaña a su amigo Sherlock Holmes mientras investigan misterios que parecen imposibles. Holmes observa detalles que otros pasan por alto y reconstruye los hechos con lógica y paciencia. Cada caso los lleva a descubrir secretos, engaños y motivos ocultos en la vida cotidiana de Londres.',
    cover: 'forest',
    fullTextUrl: 'https://www.gutenberg.org/ebooks/1661',
    fullTextSource: 'Project Gutenberg',
    fullTextLanguage: 'inglés',
    chapters: [
      {
        title: 'El detective y su método',
        content:
          'El doctor Watson comparte vivienda con Sherlock Holmes y pronto descubre su talento para observar detalles que los demás ignoran. Un visitante llega con un problema aparentemente inexplicable. Holmes reúne indicios y formula preguntas hasta reconstruir lo ocurrido.',
      },
      {
        title: 'Pistas en la ciudad',
        content:
          'En otro caso, Holmes y Watson recorren Londres siguiendo rastros pequeños: una huella, una carta o una conducta fuera de lugar. Cada testigo aporta una pieza distinta, y Holmes distingue los hechos de las suposiciones antes de proponer una explicación.',
      },
      {
        title: 'El misterio se complica',
        content:
          'Una nueva investigación parece apuntar a una solución sencilla, pero Holmes detecta una contradicción. El detective revisa la escena y considera los motivos de quienes participaron. Su paciencia permite descubrir que la pista más evidente había sido puesta para confundir.',
      },
      {
        title: 'La explicación final',
        content:
          'Holmes reúne a las personas involucradas y explica, paso a paso, cómo cada detalle encaja en el caso. Watson escucha admirado mientras el misterio se resuelve y se comprende el motivo detrás del engaño. Al terminar, ambos esperan la próxima consulta.',
      },
    ],
  },
  {
    id: 7,
    title: 'Drácula',
    author: 'Bram Stoker',
    category: 'Fantasía',
    year: 1897,
    pages: 418,
    description:
      'Jonathan Harker viaja al castillo del conde Drácula para atender un asunto de negocios y pronto descubre que es prisionero de su anfitrión. Mientras una extraña amenaza se extiende hasta Inglaterra, Mina, Lucy y sus aliados reúnen diarios y cartas para comprender lo ocurrido. Juntos buscan detener al conde antes de que su influencia alcance a más personas.',
    cover: 'night',
    fullTextUrl: 'https://www.gutenberg.org/ebooks/345',
    fullTextSource: 'Project Gutenberg',
    fullTextLanguage: 'inglés',
    chapters: [
      {
        title: 'La visita al castillo',
        content:
          'Jonathan Harker viaja a Transilvania para ayudar al conde Drácula con una compra en Inglaterra. En el castillo percibe que su anfitrión esconde algo: las puertas están cerradas y el conde aparece solo de noche. Jonathan comprende que no es un invitado libre.',
      },
      {
        title: 'Una amenaza llega a Inglaterra',
        content:
          'Drácula viaja por mar hacia Inglaterra y una serie de sucesos extraños acompaña la llegada del barco. Lucy comienza a enfermar sin explicación, mientras Mina intenta ayudarla. El doctor Seward y el profesor Van Helsing investigan los hechos y sospechan una causa sobrenatural.',
      },
      {
        title: 'Diarios y descubrimientos',
        content:
          'Mina reúne cartas, diarios y notas para ordenar los acontecimientos. El grupo descubre que Drácula se alimenta de sus víctimas y que sus escondites pueden ser localizados. Unidos por la preocupación por Lucy, deciden actuar antes de que el conde vuelva a atacar.',
      },
      {
        title: 'La persecución del conde',
        content:
          'Tras perder a Lucy, los amigos siguen las pistas de Drácula y buscan impedir que alcance a Mina. Recorren distintos lugares para destruir sus refugios, mientras el conde intenta escapar. La persecución pone a prueba su valor y su confianza mutua.',
      },
    ],
  },
  {
    id: 8,
    title: 'La llamada de la selva',
    author: 'Jack London',
    category: 'Aventura',
    year: 1903,
    pages: 172,
    description:
      'Buck vive cómodamente en California hasta que es llevado al Yukón y vendido como perro de trineo durante la fiebre del oro. En el duro paisaje del norte aprende a sobrevivir, conoce la crueldad y también la lealtad. Poco a poco escucha el llamado de la naturaleza y se acerca a una vida más salvaje.',
    cover: 'sage',
    fullTextUrl: 'https://www.gutenberg.org/ebooks/215',
    fullTextSource: 'Project Gutenberg',
    fullTextLanguage: 'inglés',
    chapters: [
      {
        title: 'Lejos de casa',
        content:
          'Buck vive en una casa soleada de California, pero es robado y vendido durante la fiebre del oro. Lo transportan al norte, donde el clima y el trato duro son completamente nuevos para él. Pronto aprende que debe adaptarse si quiere sobrevivir.',
      },
      {
        title: 'La vida del trineo',
        content:
          'Buck trabaja tirando de trineos y aprende las reglas de la manada. Compite por un lugar de respeto y descubre que la fuerza debe ir acompañada de astucia. Tras varios cambios de dueño, conoce tanto la crueldad como la generosidad.',
      },
      {
        title: 'La amistad con John Thornton',
        content:
          'Cuando Buck recibe malos tratos, John Thornton lo rescata y se convierte en su compañero más querido. El perro demuestra su lealtad y valentía, y por un tiempo encuentra un hogar. Sin embargo, los sonidos del bosque despiertan en él una llamada cada vez más fuerte.',
      },
      {
        title: 'El llamado de lo salvaje',
        content:
          'Buck se adentra poco a poco en la naturaleza y aprende a cazar y a moverse en libertad. Después de una pérdida dolorosa, rompe sus últimos vínculos con la vida doméstica y se une a los lobos. La historia muestra su transformación y su regreso a un instinto ancestral.',
      },
    ],
  },
  {
    id: 9,
    title: 'El fantasma de Canterville',
    author: 'Oscar Wilde',
    category: 'Fantasía',
    year: 1887,
    pages: 96,
    description:
      'La familia Otis se instala en una antigua mansión inglesa pese a las advertencias sobre el fantasma de Canterville. El espectro intenta asustarlos con sus apariciones, pero los nuevos habitantes responden con calma y ocurrencias prácticas. Solo Virginia se acerca a él con compasión y descubre que detrás de la leyenda hay una historia triste.',
    cover: 'mint',
    fullTextUrl: 'https://es.wikisource.org/wiki/El_fantasma_de_Canterville',
    fullTextSource: 'Wikisource',
    fullTextLanguage: 'español',
    chapters: [
      {
        title: 'La mansión encantada',
        content:
          'La familia Otis compra una antigua casa inglesa pese a las advertencias sobre una mancha misteriosa y un fantasma. Poco después, Sir Simon aparece para asustar a los nuevos habitantes. En lugar de huir, ellos responden con una tranquilidad que lo desconcierta.',
      },
      {
        title: 'Un fantasma sin público',
        content:
          'Sir Simon prueba distintos disfraces y ruidos para recuperar su fama de espectro temible. Los gemelos le preparan bromas y los adultos le ofrecen soluciones prácticas para sus problemas. El fantasma comienza a sentirse frustrado y cansado.',
      },
      {
        title: 'Virginia escucha',
        content:
          'Virginia encuentra a Sir Simon triste y agotado, y no se burla de él. El fantasma le cuenta que lleva siglos sin poder descansar debido a una antigua culpa. Le explica que solo la compasión de alguien puede ayudarlo a encontrar paz.',
      },
      {
        title: 'La paz del fantasma',
        content:
          'Virginia acompaña al fantasma y demuestra la compasión que él necesitaba. Sir Simon puede finalmente descansar, y la familia comprende el significado de su desaparición. La mansión deja de estar encantada y Virginia guarda un recuerdo especial de su amigo.',
      },
    ],
  },
  {
    id: 10,
    title: 'La metamorfosis',
    author: 'Franz Kafka',
    category: 'Novela',
    year: 1915,
    pages: 96,
    description:
      'Una mañana, Gregor Samsa despierta convertido en un enorme insecto y ya no puede acudir a su trabajo. Mientras permanece encerrado, su familia debe adaptarse a la situación y cambian sus relaciones, sus responsabilidades y la forma en que lo tratan. La historia explora el aislamiento y la necesidad de ser comprendido.',
    cover: 'gold',
    fullTextUrl: 'https://www.gutenberg.org/ebooks/5200',
    fullTextSource: 'Project Gutenberg',
    fullTextLanguage: 'inglés',
    chapters: [
      {
        title: 'La transformación',
        content:
          'Gregor Samsa despierta convertido en un insecto y, pese a su desconcierto, se preocupa primero por llegar tarde al trabajo. Su familia intenta entender qué ocurre detrás de la puerta. Cuando finalmente lo ven, el miedo y la confusión reemplazan la rutina de la casa.',
      },
      {
        title: 'Una nueva vida en casa',
        content:
          'Gregor permanece encerrado en su habitación mientras su hermana Grete le lleva comida y limpia el espacio. La familia debe buscar nuevas formas de sostenerse. Aunque él comprende sus palabras, ya no puede comunicarse como antes y se siente cada vez más apartado.',
      },
      {
        title: 'El alejamiento',
        content:
          'Con el paso del tiempo, las obligaciones pesan sobre la familia y la paciencia de Grete disminuye. Un incidente deja a Gregor herido y la convivencia se vuelve todavía más difícil. Él escucha cómo sus familiares planean continuar sin depender de su antiguo trabajo.',
      },
      {
        title: 'El final de Gregor',
        content:
          'La familia expresa que ya no puede seguir viviendo con la situación de Gregor. Debilitado y solo, él se retira y muere. Sus familiares salen de la casa y miran el futuro con una mezcla de alivio y esperanza, mientras la historia deja una reflexión sobre el aislamiento.',
      },
    ],
  },
  {
    id: 11,
    title: 'El maravilloso mago de Oz',
    author: 'L. Frank Baum',
    category: 'Fantasía',
    year: 1900,
    pages: 154,
    description:
      'Un ciclón lleva a Dorothy y a su perro Toto desde Kansas hasta la tierra de Oz. Para encontrar el camino de regreso, siguen el camino de baldosas amarillas rumbo a la Ciudad Esmeralda y hacen amistad con un Espantapájaros, un Leñador de Hojalata y un León. Cada uno busca algo que cree no tener, y el viaje les ayuda a descubrir su propio valor.',
    cover: 'forest',
    fullTextUrl: 'https://www.gutenberg.org/ebooks/55',
    fullTextSource: 'Project Gutenberg',
    fullTextLanguage: 'inglés',
    chapters: [
      {
        title: 'El ciclón y la tierra de Oz',
        content:
          'Un ciclón arrastra la casa de Dorothy y a su perro Toto hasta una tierra desconocida. Allí la niña descubre que ha llegado a Oz y que su casa ha caído sobre una bruja malvada. Para volver a Kansas, debe encontrar al poderoso Mago de Oz en la Ciudad Esmeralda.',
      },
      {
        title: 'Nuevos compañeros',
        content:
          'En el camino de baldosas amarillas, Dorothy conoce a un Espantapájaros que desea tener cerebro, a un Leñador de Hojalata que quiere un corazón y a un León que busca valor. Los cuatro emprenden juntos el viaje y se ayudan ante cada obstáculo.',
      },
      {
        title: 'La Ciudad Esmeralda',
        content:
          'El grupo llega a la Ciudad Esmeralda y pide ayuda al Mago, quien acepta escucharlos con una condición: deben enfrentarse a la bruja del Oeste. Los amigos atraviesan nuevos peligros y descubren que trabajar en equipo es más importante que sus temores.',
      },
      {
        title: 'El deseo de volver a casa',
        content:
          'Tras vencer a la bruja, los viajeros regresan para reclamar lo prometido. El Mago revela que las cualidades que buscaban ya se manifestaban en sus actos. Dorothy descubre que puede volver a Kansas y se despide de sus amigos, llevando consigo lo aprendido.',
      },
    ],
  },
  {
    id: 12,
    title: 'La vuelta al mundo en ochenta días',
    author: 'Julio Verne',
    category: 'Aventura',
    year: 1873,
    pages: 288,
    description:
      'El reservado Phileas Fogg apuesta que puede dar la vuelta al mundo en ochenta días y parte de inmediato con su asistente Passepartout. Trenes retrasados, barcos y rutas inesperadas ponen a prueba su puntualidad en cada etapa. Mientras un detective lo sigue por error, el viaje convierte una apuesta en una aventura llena de encuentros y sorpresas.',
    cover: 'sage',
    fullTextUrl: 'https://es.wikisource.org/wiki/La_vuelta_al_mundo_en_ochenta_d%C3%ADas',
    fullTextSource: 'Wikisource',
    fullTextLanguage: 'español',
    chapters: [
      {
        title: 'Una apuesta audaz',
        content:
          'Phileas Fogg lleva una vida ordenada en Londres hasta que una conversación en su club lo impulsa a aceptar una apuesta: dará la vuelta al mundo en ochenta días. Sale esa misma noche acompañado por su nuevo asistente, Passepartout, con un horario muy preciso.',
      },
      {
        title: 'La persecución comienza',
        content:
          'Durante el viaje, el detective Fix confunde a Fogg con un ladrón buscado y comienza a seguirlo. La pareja cruza países y mares, enfrentando retrasos y cambios de ruta. Passepartout aporta ingenio y energía cuando los planes se complican.',
      },
      {
        title: 'Desvíos y rescates',
        content:
          'En la India, Fogg y Passepartout ayudan a Aouda a escapar de un destino injusto, y ella se une a su viaje. Cada nuevo transporte ofrece oportunidades y riesgos. Aunque Fix espera una orden para detener a Fogg, la expedición continúa contra el reloj.',
      },
      {
        title: 'La llegada a Londres',
        content:
          'Tras cruzar el Pacífico y América, el grupo llega a Londres creyendo que ha perdido la apuesta por unos minutos. Fogg descubre que, al viajar hacia el este, ha ganado un día al calendario. Llega a tiempo al club y, más importante, encuentra una nueva vida junto a Aouda.',
      },
    ],
  },
];

const titleQuery = ref('');
const authorQuery = ref('');
const yearQuery = ref('');
const selectedCategory = ref('Todos');
const selectedBook = ref<Book | null>(null);
const isDetailsOpen = ref(false);
const isReading = ref(false);
const currentChapterIndex = ref(0);

const categories = ['Todos', ...new Set(books.map((book) => book.category))];

const filteredBooks = computed(() => {
  const title = normalize(titleQuery.value.trim());
  const author = normalize(authorQuery.value.trim());
  const year = yearQuery.value.trim();

  return books.filter((book) => {
    const matchesCategory = selectedCategory.value === 'Todos' || book.category === selectedCategory.value;
    const matchesTitle = !title || normalize(book.title).includes(title);
    const matchesAuthor = !author || normalize(book.author).includes(author);
    const matchesYear = !year || String(book.year).includes(year);
    return matchesCategory && matchesTitle && matchesAuthor && matchesYear;
  });
});

function normalize(value: string) {
  return value
    .normalize('NFD')
    .replace(/[\u0300-\u036f]/g, '')
    .toLocaleLowerCase();
}

function showDetails(book: Book) {
  selectedBook.value = book;
  isReading.value = false;
  currentChapterIndex.value = 0;
  isDetailsOpen.value = true;
}

function startReading() {
  currentChapterIndex.value = 0;
  isReading.value = true;
}

function previousChapter() {
  currentChapterIndex.value = Math.max(0, currentChapterIndex.value - 1);
}

function nextChapter() {
  if (!selectedBook.value) return;
  currentChapterIndex.value = Math.min(selectedBook.value.chapters.length - 1, currentChapterIndex.value + 1);
}

function closeDetails() {
  isDetailsOpen.value = false;
  isReading.value = false;
  currentChapterIndex.value = 0;
  selectedBook.value = null;
}

function clearFilters() {
  titleQuery.value = '';
  authorQuery.value = '';
  yearQuery.value = '';
  selectedCategory.value = 'Todos';
}
</script>

<style scoped>
.books-content {
  --background:
    radial-gradient(ellipse at 92% 9%, rgb(230 187 101 / 11%), transparent 25%),
    radial-gradient(ellipse at 4% 42%, rgb(70 143 100 / 8%), transparent 24%), #f5f7f1;
}

.catalog-page {
  width: min(1120px, 100%);
  margin: 0 auto;
  padding: 34px 28px 56px;
}

.catalog-hero {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: space-between;
  min-height: 214px;
  overflow: hidden;
  padding: 38px 44px;
  border-radius: 24px;
  background:
    radial-gradient(circle at 83% 18%, rgb(237 195 104 / 45%), transparent 19%),
    radial-gradient(circle at 72% 112%, rgb(87 174 119 / 50%), transparent 34%),
    linear-gradient(115deg, #123f32 5%, #1c6848 58%, #347d4d);
  color: #fff;
  box-shadow: 0 18px 38px rgb(22 73 47 / 18%);
}

.catalog-hero::after {
  position: absolute;
  right: 118px;
  bottom: -132px;
  width: 280px;
  height: 280px;
  border: 1px solid rgb(255 255 255 / 17%);
  border-radius: 50%;
  content: '';
  box-shadow:
    0 0 0 28px rgb(255 255 255 / 4%),
    0 0 0 58px rgb(255 255 255 / 3%);
}

.hero-copy,
.hero-icon {
  position: relative;
  z-index: 1;
}

.eyebrow {
  margin: 0;
  color: #4a936d;
  font-size: 0.72rem;
  font-weight: 800;
  letter-spacing: 0.14em;
}

.hero-copy .eyebrow {
  color: #b7e1c4;
}

.hero-copy h1 {
  max-width: 560px;
  margin: 12px 0 8px;
  font-size: clamp(1.8rem, 4vw, 2.7rem);
  font-weight: 750;
  letter-spacing: -0.045em;
  line-height: 1.12;
}

.hero-copy > p:last-child {
  margin: 0;
  color: #d3e7d9;
  font-size: 0.98rem;
}

.hero-icon {
  display: grid;
  width: 112px;
  height: 112px;
  place-items: center;
  margin-right: 36px;
  border: 1px solid rgb(255 255 255 / 35%);
  border-radius: 30px;
  background: linear-gradient(145deg, rgb(255 255 255 / 24%), rgb(255 255 255 / 7%));
  color: #fff2c9;
  font-size: 3.8rem;
  transform: rotate(7deg);
  box-shadow: 0 12px 30px rgb(5 42 25 / 18%);
}

.catalog-section {
  margin-top: 36px;
}

.section-heading {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  margin-bottom: 20px;
}

.section-heading h2 {
  margin: 7px 0 4px;
  color: #1c342a;
  font-size: 1.55rem;
  letter-spacing: -0.03em;
}

.result-count {
  margin: 0;
  color: #748178;
  font-size: 0.9rem;
}

.catalog-total {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 10px 14px;
  border: 1px solid #f1dfb8;
  border-radius: 999px;
  background: linear-gradient(135deg, #fffdf6, #fff5dc);
  color: #88611e;
  font-size: 0.86rem;
  font-weight: 700;
  white-space: nowrap;
}

.search-panel {
  position: relative;
  overflow: hidden;
  margin-bottom: 24px;
  padding: 20px;
  border: 1px solid #e4e6d9;
  border-radius: 18px;
  background:
    radial-gradient(ellipse at 100% 0%, rgb(241 216 163 / 24%), transparent 38%), linear-gradient(135deg, #fff, #fbfcf7);
  box-shadow: 0 10px 28px rgb(59 77 44 / 7%);
}

.filter-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 14px;
}

.filter-field {
  min-width: 0;
}

.filter-field > span {
  display: block;
  margin-bottom: 9px;
  color: #35483a;
  font-size: 0.84rem;
  font-weight: 650;
}

.search-label {
  display: block;
  color: #3c5044;
  font-size: 0.84rem;
  font-weight: 650;
}

.category-filter {
  margin-top: 17px;
}

.search-field {
  display: flex;
  align-items: center;
  gap: 12px;
  min-height: 50px;
  padding: 0 14px;
  border: 1px solid #dce5d8;
  border-radius: 12px;
  background: rgb(255 255 255 / 86%);
  color: #548064;
  transition:
    border-color 160ms ease,
    box-shadow 160ms ease;
}

.search-field:focus-within {
  border-color: #559568;
  background: #fff;
  box-shadow:
    0 0 0 3px rgb(59 138 91 / 13%),
    0 4px 12px rgb(59 138 91 / 8%);
}

.search-field > ion-icon {
  flex: 0 0 auto;
  font-size: 1.2rem;
}

.search-field input {
  width: 100%;
  min-width: 0;
  border: 0;
  outline: 0;
  background: transparent;
  color: #243c2d;
  font: inherit;
  font-size: 0.94rem;
}

.search-field input::placeholder {
  color: #9aa79d;
}

.clear-search {
  display: grid;
  width: 30px;
  height: 30px;
  flex: 0 0 auto;
  place-items: center;
  border: 0;
  border-radius: 50%;
  background: transparent;
  color: #738178;
  cursor: pointer;
  font-size: 1.1rem;
}

.clear-search:hover {
  background: #edf4ee;
}

.category-list {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-top: 9px;
}

.category-chip {
  padding: 7px 13px;
  border: 1px solid #e5e5d9;
  border-radius: 999px;
  background: linear-gradient(140deg, #fff, #f8faf3);
  color: #637169;
  cursor: pointer;
  font: inherit;
  font-size: 0.8rem;
  transition:
    background 150ms ease,
    border-color 150ms ease,
    color 150ms ease;
}

.category-chip:hover {
  border-color: #dfc77e;
  background: #fff9e9;
  color: #276344;
}

.category-chip-active {
  border-color: #26734a;
  background: linear-gradient(135deg, #26734a, #3e8b58);
  color: #fff;
  box-shadow: 0 4px 10px rgb(38 115 74 / 20%);
}

.book-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 18px;
}

.book-card {
  display: flex;
  min-width: 0;
  overflow: hidden;
  flex-direction: column;
  border: 1px solid #e4e8dd;
  border-radius: 17px;
  background: linear-gradient(160deg, #fff 58%, #fbfcf7);
  box-shadow: 0 8px 22px rgb(48 69 44 / 7%);
  transition:
    transform 170ms ease,
    box-shadow 170ms ease;
}

.book-card:hover {
  box-shadow: 0 16px 30px rgb(48 69 44 / 14%);
  transform: translateY(-3px);
}

.book-cover {
  position: relative;
  isolation: isolate;
  display: flex;
  min-height: 132px;
  align-items: center;
  justify-content: center;
  flex-direction: column;
  gap: 8px;
  color: rgb(255 255 255 / 92%);
  overflow: hidden;
}

.book-cover::before {
  position: absolute;
  z-index: -1;
  top: -40px;
  right: -24px;
  width: 150px;
  height: 150px;
  border: 1px solid rgb(255 255 255 / 23%);
  border-radius: 50%;
  content: '';
  box-shadow:
    0 0 0 18px rgb(255 255 255 / 7%),
    0 0 0 38px rgb(255 255 255 / 5%);
}

.book-cover::after {
  position: absolute;
  z-index: -1;
  bottom: -30px;
  left: -20px;
  width: 90px;
  height: 90px;
  border-radius: 22px;
  background: rgb(255 255 255 / 10%);
  content: '';
  transform: rotate(35deg);
}

.book-cover ion-icon {
  font-size: 2.7rem;
  filter: drop-shadow(0 5px 8px rgb(0 0 0 / 17%));
}

.book-cover span,
.detail-cover span {
  font-size: 0.62rem;
  font-weight: 800;
  letter-spacing: 0.2em;
}

.cover-forest {
  background: linear-gradient(135deg, #164b3a, #31855a 62%, #72a36a);
}

.cover-sage {
  background: linear-gradient(135deg, #596e48, #8f9e5e 60%, #c1ae68);
}

.cover-night {
  background: linear-gradient(135deg, #202f48, #49546c 60%, #92705f);
}

.cover-mint {
  background: linear-gradient(135deg, #287c70, #55aa8b 62%, #9ac27f);
}

.cover-gold {
  background: linear-gradient(135deg, #8b573b, #c4864c 60%, #ddba68);
}

.book-card-content {
  display: flex;
  flex: 1;
  align-items: flex-start;
  flex-direction: column;
  padding: 17px 18px 14px;
}

.book-category {
  display: inline-block;
  padding: 5px 9px;
  border-radius: 999px;
  background: linear-gradient(135deg, #e6f4e9, #f2f6d9);
  color: #39734d;
  font-size: 0.7rem;
  font-weight: 700;
}

.book-card h3 {
  margin: 11px 0 4px;
  color: #20372a;
  font-size: 1.04rem;
  font-weight: 720;
  line-height: 1.35;
}

.book-author {
  margin: 0;
  color: #758178;
  font-size: 0.85rem;
}

.book-story-preview {
  display: -webkit-box;
  overflow: hidden;
  margin: 10px 0 0;
  color: #69756c;
  font-size: 0.8rem;
  line-height: 1.55;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 3;
}

.book-meta {
  display: flex;
  flex-wrap: wrap;
  margin-top: auto;
  gap: 14px;
  padding-top: 14px;
  color: #849087;
  font-size: 0.76rem;
}

.read-button {
  min-height: 40px;
  align-self: flex-start;
  margin: 12px 0 0;
  --background: linear-gradient(110deg, #26734a, #438b52);
  --background-hover: linear-gradient(110deg, #1d603c, #347343);
  --border-radius: 11px;
  --box-shadow: 0 5px 12px rgb(38 115 74 / 20%);
  --color: #fff;
  --padding-start: 16px;
  --padding-end: 14px;
  font-size: 0.85rem;
  font-weight: 700;
  text-transform: none;
  transition: transform 160ms ease;
}

.read-button:hover {
  transform: translateY(-2px);
}

.read-button ion-icon {
  font-size: 1rem;
}

.empty-state {
  display: flex;
  min-height: 260px;
  align-items: center;
  justify-content: center;
  flex-direction: column;
  padding: 28px;
  border: 1px dashed #cbd9ce;
  border-radius: 18px;
  background: #fff;
  text-align: center;
}

.empty-icon {
  display: grid;
  width: 54px;
  height: 54px;
  place-items: center;
  border-radius: 17px;
  background: linear-gradient(135deg, #e0f2e5, #fff0cf);
  color: #398258;
  font-size: 1.6rem;
}

.empty-state h3 {
  margin: 15px 0 5px;
  color: #243b2c;
  font-size: 1.08rem;
}

.empty-state p {
  margin: 0;
  color: #78857b;
  font-size: 0.88rem;
}

.reset-button {
  margin-top: 16px;
  --border-color: #b9d1bf;
  --border-radius: 10px;
  --color: #2c7047;
  font-size: 0.84rem;
  text-transform: none;
}

.home-button {
  --background: rgba(var(--ion-color-primary-rgb), 0.1);
  --border-radius: 18px;
  --color: var(--ion-color-primary);
  --padding-start: 12px;
  --padding-end: 14px;
  font-weight: 600;
}

.home-button ion-icon {
  margin-inline-end: 6px;
}

.detail-content {
  --background:
    radial-gradient(ellipse at 10% 12%, rgb(82 135 82 / 10%), transparent 32%),
    radial-gradient(ellipse at 94% 7%, rgb(230 187 101 / 18%), transparent 30%), #f4f6ef;
}

.detail-panel {
  position: relative;
  display: grid;
  width: min(960px, calc(100% - 48px));
  min-height: min(680px, calc(100% - 64px));
  grid-template-columns: minmax(240px, 0.72fr) minmax(0, 1.28fr);
  align-items: stretch;
  gap: clamp(26px, 5vw, 56px);
  margin: 0 auto;
  padding: 64px clamp(28px, 5vw, 60px) 48px;
  border: 1px solid rgb(219 225 210 / 90%);
  border-radius: 26px;
  background: linear-gradient(145deg, rgb(255 255 255 / 97%), rgb(250 250 242 / 97%));
  box-shadow: 0 28px 80px rgb(34 53 37 / 13%);
}

.reader-panel {
  position: relative;
  width: min(980px, calc(100% - 48px));
  min-height: 100%;
  margin: 0 auto;
  padding: 62px clamp(24px, 5vw, 60px) 46px;
}

.reader-heading {
  padding-right: 36px;
}

.reader-heading .eyebrow {
  display: flex;
  align-items: center;
  gap: 7px;
  color: #a27a36;
}

.reader-heading .eyebrow ion-icon {
  font-size: 0.95rem;
}

.reader-heading h2 {
  margin: 9px 0 6px;
  color: #1e3829;
  font-size: clamp(1.6rem, 4vw, 2.2rem);
  letter-spacing: -0.035em;
  font-family: Georgia, 'Times New Roman', serif;
}

.reader-heading > p:last-child {
  margin: 0;
  color: #718077;
  font-size: 0.9rem;
  line-height: 1.5;
}

.reader-toc {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 8px;
  margin: 22px 0 14px;
  padding: 14px 16px;
  border: 1px solid #e8dfc9;
  border-radius: 15px;
  background:
    radial-gradient(ellipse at 100% 0%, rgb(218 190 130 / 13%), transparent 48%),
    linear-gradient(135deg, #fffefa, #f7f8ef);
  box-shadow: 0 8px 20px rgb(65 73 47 / 5%);
}

.toc-label {
  margin-right: 4px;
  color: #7d693f;
  font-size: 0.76rem;
  font-weight: 800;
  letter-spacing: 0.06em;
  text-transform: uppercase;
}

.toc-chapter {
  padding: 7px 10px;
  border: 1px solid #e6e5d9;
  border-radius: 999px;
  background: rgb(255 255 255 / 85%);
  color: #56685a;
  cursor: pointer;
  font: inherit;
  font-size: 0.75rem;
}

.toc-chapter:hover,
.toc-chapter-active {
  border-color: #54845b;
  background: linear-gradient(135deg, #e5f1e4, #fbf2da);
  color: #285d3b;
}

.book-page {
  position: relative;
  display: flex;
  min-height: 500px;
  flex-direction: column;
  padding: 42px clamp(28px, 8vw, 92px) 28px;
  border: 1px solid #e5d7b8;
  border-radius: 4px 22px 22px 4px;
  background:
    linear-gradient(90deg, rgb(142 111 60 / 14%) 0, rgb(142 111 60 / 5%) 2%, transparent 7%, transparent 100%),
    repeating-linear-gradient(0deg, transparent 0, transparent 34px, rgb(127 151 115 / 6%) 35px),
    linear-gradient(135deg, #fffefb, #faf4e4);
  box-shadow:
    -4px 4px 0 #e5d7ba,
    -8px 8px 0 #f1e8d4,
    0 23px 42px rgb(64 55 35 / 17%);
}

.book-page::before {
  position: absolute;
  top: 0;
  bottom: 0;
  left: 17px;
  width: 1px;
  background: rgb(173 137 77 / 20%);
  content: '';
}

.book-page-top,
.book-page-bottom {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  color: #8e7a54;
  font-family: Georgia, 'Times New Roman', serif;
  font-size: 0.68rem;
  font-weight: 700;
  letter-spacing: 0.1em;
  text-transform: uppercase;
}

.book-page-rule {
  height: 1px;
  margin: 14px 0 35px;
  background: linear-gradient(90deg, transparent, #cbb98e 10%, #cbb98e 90%, transparent);
}

.book-page h3 {
  margin: 0;
  color: #2b4934;
  font-family: Georgia, 'Times New Roman', serif;
  font-size: clamp(1.4rem, 3vw, 1.9rem);
  font-weight: 600;
  line-height: 1.3;
  text-align: center;
}

.chapter-text {
  flex: 1;
  max-width: 680px;
  margin: 30px auto 38px;
  color: #403d32;
  font-family: Georgia, 'Times New Roman', serif;
  font-size: 1.08rem;
  line-height: 2.05;
  text-align: justify;
  text-indent: 1.6em;
}

.book-page-bottom {
  padding-top: 13px;
  border-top: 1px solid rgb(172 151 111 / 35%);
  font-size: 0.64rem;
}

.reader-content-note {
  margin: 23px 0 0;
  padding: 11px 14px;
  border-left: 3px solid #c39b4e;
  border-radius: 0 9px 9px 0;
  background: #fff8e8;
  color: #79643d;
  font-size: 0.76rem;
  line-height: 1.55;
}

.reader-navigation {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  margin-top: 21px;
}

.reader-page-count {
  color: #68796c;
  font-size: 0.78rem;
  font-weight: 700;
  text-align: center;
}

.chapter-nav-button {
  --border-color: #b8cdbb;
  --border-radius: 11px;
  --color: #356847;
  font-weight: 650;
  text-transform: none;
}

.next-button {
  margin: 0;
  --border-radius: 11px;
}

.close-button {
  position: absolute;
  top: 16px;
  right: 18px;
  z-index: 1;
  width: 42px;
  height: 42px;
  border: 1px solid #e2e8dd;
  border-radius: 50%;
  background: rgb(255 255 255 / 88%);
  --color: #526357;
  font-size: 1.25rem;
  box-shadow: 0 5px 14px rgb(40 60 43 / 8%);
}

.detail-cover {
  position: relative;
  isolation: isolate;
  overflow: hidden;
  display: flex;
  min-height: 430px;
  align-items: center;
  justify-content: flex-start;
  flex-direction: column;
  gap: 16px;
  padding: 50px 28px 36px;
  border: 7px solid rgb(255 255 255 / 24%);
  border-radius: 9px 21px 21px 9px;
  color: rgb(255 255 255 / 95%);
  text-align: center;
  box-shadow:
    inset 9px 0 0 rgb(0 0 0 / 12%),
    inset 12px 0 0 rgb(255 255 255 / 13%),
    0 22px 42px rgb(22 61 39 / 22%);
}

.detail-cover::before {
  position: absolute;
  z-index: -1;
  inset: 14px;
  border: 1px solid rgb(255 255 255 / 36%);
  border-radius: 50%;
  content: '';
  clip-path: inset(0 0 0 0);
}

.detail-cover ion-icon {
  margin-top: auto;
  font-size: 4.2rem;
  filter: drop-shadow(0 8px 12px rgb(0 0 0 / 24%));
}

.detail-cover strong {
  max-width: 240px;
  font-family: Georgia, 'Times New Roman', serif;
  font-size: clamp(1.4rem, 2.8vw, 2rem);
  line-height: 1.25;
  text-shadow: 0 3px 9px rgb(0 0 0 / 18%);
}

.cover-ornament {
  color: #f5df9e;
  font-size: 1.5rem;
}

.cover-edition {
  color: rgb(255 255 255 / 82%);
  font-size: 0.59rem;
  font-weight: 800;
  letter-spacing: 0.2em;
}

.cover-author {
  margin-top: 2px;
  color: rgb(255 255 255 / 86%);
  font-family: Georgia, 'Times New Roman', serif;
  font-size: 0.9rem;
  font-style: italic;
}

.detail-info h2 {
  margin: 13px 0 6px;
  color: #1e3829;
  font-size: clamp(1.5rem, 4vw, 2rem);
  font-family: Georgia, 'Times New Roman', serif;
  line-height: 1.2;
}

.detail-author {
  margin: 0;
  color: #698071;
  font-size: 0.95rem;
}

.story-section {
  margin: 20px 0;
  padding: 20px;
  border: 1px solid #e7dfc9;
  border-radius: 17px;
  background:
    radial-gradient(ellipse at 100% 0%, rgb(240 213 155 / 25%), transparent 48%),
    linear-gradient(145deg, #fffefb, #f3f7ed);
  box-shadow: 0 8px 22px rgb(64 77 44 / 5%);
}

.story-section h3 {
  display: flex;
  align-items: center;
  gap: 8px;
  margin: 0;
  color: #376444;
  font-size: 0.98rem;
}

.story-section h3 ion-icon {
  color: #b3883e;
  font-size: 1.15rem;
}

.detail-description {
  margin: 10px 0 0;
  color: #536258;
  font-size: 0.92rem;
  line-height: 1.75;
}

.detail-facts {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 12px;
  margin: 0;
}

.detail-facts div {
  padding: 12px;
  border: 1px solid #e7e5d8;
  border-radius: 12px;
  background: linear-gradient(145deg, #fff, #fffdf5);
  box-shadow: 0 4px 12px rgb(64 77 44 / 4%);
}

.detail-facts dt {
  color: #829087;
  font-size: 0.7rem;
}

.detail-facts dd {
  margin: 5px 0 0;
  color: #304b38;
  font-size: 0.87rem;
  font-weight: 700;
}

.done-button {
  margin-top: 20px;
  --background: linear-gradient(100deg, #26734a, #438b52);
  --background-hover: #1d603c;
  --border-radius: 11px;
  --box-shadow: none;
  font-weight: 650;
  text-transform: none;
}

.summary-button {
  margin-top: 12px;
  --border-color: #9cbea3;
  --border-radius: 11px;
  --color: #356847;
  font-weight: 650;
  text-transform: none;
}

.full-book-button {
  margin-top: 16px;
  --background: linear-gradient(110deg, #a77728, #d0a64f);
  --background-hover: #91651f;
  --border-radius: 11px;
  --box-shadow: 0 6px 15px rgb(150 107 34 / 20%);
  --color: #fff;
  font-weight: 700;
  text-transform: none;
}

.full-book-source {
  margin: 8px 0 0;
  color: #788178;
  font-size: 0.75rem;
  text-align: center;
}

@media (max-width: 850px) {
  .book-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .filter-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .detail-panel {
    gap: 22px;
    padding-inline: 24px;
  }

  .detail-cover {
    min-height: 360px;
    padding: 38px 20px 30px;
  }

  .reader-panel {
    padding-inline: 24px;
  }
}

@media (max-width: 600px) {
  .catalog-page {
    padding: 22px 16px 38px;
  }

  .catalog-hero {
    min-height: 190px;
    padding: 28px 24px;
    border-radius: 19px;
  }

  .hero-icon {
    width: 70px;
    height: 70px;
    margin-right: 0;
    border-radius: 20px;
    font-size: 2.5rem;
  }

  .hero-copy > p:last-child {
    max-width: 300px;
    font-size: 0.88rem;
    line-height: 1.5;
  }

  .catalog-section {
    margin-top: 28px;
  }

  .section-heading h2 {
    font-size: 1.3rem;
  }

  .catalog-total {
    gap: 5px;
    padding: 8px 10px;
    font-size: 0.75rem;
  }

  .search-panel {
    padding: 15px;
  }

  .filter-grid {
    grid-template-columns: 1fr;
    gap: 12px;
  }

  .book-grid {
    grid-template-columns: 1fr;
    gap: 13px;
  }

  .book-card {
    display: grid;
    grid-template-columns: 112px minmax(0, 1fr);
  }

  .book-cover {
    min-height: 100%;
  }

  .book-cover ion-icon {
    font-size: 2.1rem;
  }

  .book-cover span {
    font-size: 0.48rem;
  }

  .book-card-content {
    padding: 14px 13px 10px;
  }

  .book-card h3 {
    font-size: 0.94rem;
  }

  .book-meta {
    gap: 8px;
    padding-top: 11px;
    font-size: 0.69rem;
  }

  .read-button {
    margin-top: 6px;
  }

  .detail-panel {
    display: block;
    width: calc(100% - 24px);
    min-height: calc(100% - 24px);
    margin: 12px auto;
    padding: 58px 18px 24px;
    border-radius: 20px;
  }

  .detail-cover {
    min-height: 330px;
    margin-bottom: 27px;
    padding: 30px 22px 26px;
  }

  .detail-cover strong {
    max-width: 260px;
    font-size: 1.65rem;
  }

  .detail-info h2 {
    font-size: 1.7rem;
  }

  .story-section {
    padding: 16px;
  }

  .detail-facts {
    gap: 8px;
  }

  .detail-facts div {
    padding: 10px;
  }

  .reader-panel {
    padding: 56px 16px 24px;
  }

  .reader-toc {
    gap: 6px;
    padding: 10px;
  }

  .toc-chapter {
    padding: 6px 8px;
    font-size: 0.69rem;
  }

  .book-page {
    min-height: 370px;
    padding: 27px 22px 19px 30px;
    border-radius: 4px 13px 13px 4px;
  }

  .book-page::before {
    left: 14px;
  }

  .book-page-rule {
    margin: 10px 0 23px;
  }

  .book-page-top,
  .book-page-bottom {
    font-size: 0.58rem;
  }

  .chapter-text {
    margin: 20px auto 28px;
    font-size: 0.94rem;
    line-height: 1.85;
  }

  .reader-navigation {
    flex-wrap: wrap;
    gap: 8px;
  }

  .reader-page-count {
    order: 3;
    width: 100%;
  }

  .reader-navigation .done-button,
  .reader-navigation .chapter-nav-button {
    flex: 1;
    margin: 0;
  }

  .detail-cover {
    min-height: 170px;
    margin-bottom: 24px;
  }

  .detail-cover ion-icon {
    font-size: 3.3rem;
  }
}

@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    scroll-behavior: auto !important;
    transition-duration: 0.01ms !important;
  }
}
</style>
