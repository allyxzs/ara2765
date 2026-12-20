# ARA 2765 · Tracker · Owls — Usage Guide

![Banner](banner.svg)

## English

### What this agent is for
ARA 2765 is a local-first owl Tracker. It helps you notice, record and revisit signs of owls — calls at dusk, pellets under a regular perch, whitewash on a trunk, a silent shape crossing a clearing — without sending your observations anywhere. Everything runs from a single `index.html` page, so it works in the field, at a cabin, or on a school computer with no account and no connection.

### Getting started
1. Open `index.html` in any modern browser, or visit the published GitHub Pages site.
2. Choose your language (EN, PT or ES) with the language switcher; the whole interface, facts, quiz and species cards change together.
3. Read the six owl facts to prime your eye and ear before a walk: silent flight, facial discs that funnel sound, and asymmetric ears for pinpointing prey in the dark.
4. Browse the six species cards and note which owls are plausible in your habitat — barn owls over open ground, tawny owls in woodland, little owls near farms and stone walls.

### A tracking session, step by step
- **Before dusk:** pick a fixed listening point and note the time, wind and cloud cover in the log. Arriving early matters more than walking far.
- **Listening:** stay still for ten minutes. Log each call with direction and distance estimate; a tracker records absence too, so a silent evening is still data.
- **Signs by day:** check the base of likely perch trees for pellets and feathers. Photograph, do not collect, and never disturb a roosting bird for a closer look.
- **Quiz check:** after the session, answer the 3-question quiz. Wrong answers point you back to the fact or species card you should reread before the next outing.
- **Review:** revisit your log weekly and compare nights. Patterns — the same call from the same oak at the same hour — are the real reward of tracking.

### Privacy and ethics
The agent is local-first: your log stays in your browser (localStorage, under the `ara2765:` prefix) unless you export it yourself. Keep exact nest and roost locations out of public posts; owls are sensitive to repeated disturbance, especially in the breeding season. Observe from a distance, avoid playback calls near nests, and leave pellets and feathers where you found them.

### Troubleshooting
If the page looks unstyled, hard-refresh once. If your log seems missing, check you are in the same browser profile — local storage is per browser. To verify the repository itself, run `node tests/run.mjs`; it checks file presence, trilingual parity and the six facts, quiz questions and species entries.

## Português

### Para que serve este agente
O ARA 2765 é um Rastreador (Tracker) de corujas com abordagem local-first. Ele ajuda você a perceber, registrar e revisitar sinais de corujas — vocalizações ao entardecer, egagrópilas sob um poleiro habitual, marcas brancas no tronco, uma silhueta silenciosa cruzando a clareira — sem enviar suas observações para lugar nenhum. Tudo roda a partir de uma única página `index.html`, então funciona no campo, numa cabana ou num computador da escola, sem conta e sem conexão.

### Primeiros passos
1. Abra o `index.html` em qualquer navegador moderno ou visite o site publicado no GitHub Pages.
2. Escolha o idioma (EN, PT ou ES) no seletor; toda a interface, os fatos, o quiz e os cartões de espécies mudam juntos.
3. Leia os seis fatos sobre corujas para preparar olhos e ouvidos antes da caminhada: voo silencioso, disco facial que canaliza o som e orelhas assimétricas para localizar presas no escuro.
4. Explore os seis cartões de espécies e anote quais corujas são plausíveis no seu habitat — corujas-das-torres em áreas abertas, corujas-do-mato em florestas, corujinhas perto de fazendas e muros de pedra.

### Uma sessão de rastreamento, passo a passo
- **Antes do entardecer:** escolha um ponto fixo de escuta e anote hora, vento e nuvens no registro. Chegar cedo importa mais do que andar longe.
- **Escuta:** fique imóvel por dez minutos. Registre cada vocalização com direção e distância estimada; um rastreador também registra a ausência, então uma noite silenciosa ainda é dado.
- **Sinais durante o dia:** verifique a base de árvores prováveis de poleiro em busca de egagrópilas e penas. Fotografe, não colete, e nunca perturbe uma ave em repouso para chegar mais perto.
- **Verificação no quiz:** depois da sessão, responda ao quiz de 3 perguntas. Erros apontam para o fato ou cartão de espécie que você deve reler antes da próxima saída.
- **Revisão:** revisite seu registro semanalmente e compare as noites. Padrões — a mesma vocalização do mesmo carvalho, na mesma hora — são a verdadeira recompensa do rastreamento.

### Privacidade e ética
O agente é local-first: seu registro fica no navegador (localStorage, com o prefixo `ara2765:`), a menos que você o exporte. Não publique localizações exatas de ninhos e poleiros; corujas são sensíveis a perturbações repetidas, sobretudo na época de reprodução. Observe à distância, evite playback perto de ninhos e deixe egagrópilas e penas onde as encontrou.

### Solução de problemas
Se a página parecer sem estilo, recarregue forçando a atualização. Se o registro parecer sumido, confirme que está no mesmo perfil do navegador — o armazenamento local é por navegador. Para verificar o repositório, rode `node tests/run.mjs`; ele confere arquivos, paridade trilíngue e os seis fatos, perguntas do quiz e espécies.

## Español

### Para qué sirve este agente
ARA 2765 es un Rastreador (Tracker) de búhos con enfoque local-first. Te ayuda a notar, registrar y revisitar señales de búhos — llamadas al atardecer, egagrópilas bajo una percha habitual, marcas blancas en un tronco, una silueta silenciosa cruzando un claro — sin enviar tus observaciones a ningún sitio. Todo funciona desde una sola página `index.html`, así que sirve en el campo, en una cabaña o en un ordenador escolar, sin cuenta y sin conexión.

### Primeros pasos
1. Abre `index.html` en cualquier navegador moderno o visita el sitio publicado en GitHub Pages.
2. Elige tu idioma (EN, PT o ES) con el selector; toda la interfaz, los datos, el cuestionario y las fichas de especies cambian a la vez.
3. Lee los seis datos sobre búhos para preparar la vista y el oído antes de salir: vuelo silencioso, discos faciales que canalizan el sonido y oídos asimétricos para localizar presas en la oscuridad.
4. Revisa las seis fichas de especies y anota qué búhos son plausibles en tu hábitat: lechuzas comunes en terrenos abiertos, cárabos en bosques, mochuelos cerca de granjas y muros de piedra.

### Una sesión de rastreo, paso a paso
- **Antes del atardecer:** elige un punto fijo de escucha y anota hora, viento y nubosidad en el registro. Llegar temprano importa más que caminar lejos.
- **Escucha:** quédate quieto diez minutos. Registra cada llamada con dirección y distancia estimada; un rastreador también registra la ausencia, así que una noche silenciosa sigue siendo un dato.
- **Señales de día:** revisa la base de árboles probables de percha en busca de egagrópilas y plumas. Fotografía, no recojas, y nunca molestes a un ave en reposo para acercarte.
- **Comprobación con el cuestionario:** tras la sesión, responde el cuestionario de 3 preguntas. Los errores te señalan el dato o la ficha que debes releer antes de la próxima salida.
- **Revisión:** revisa tu registro cada semana y compara las noches. Los patrones —la misma llamada desde el mismo roble a la misma hora— son la verdadera recompensa del rastreo.

### Privacidad y ética
El agente es local-first: tu registro permanece en tu navegador (localStorage, con el prefijo `ara2765:`) salvo que lo exportes tú. No publiques ubicaciones exactas de nidos y dormideros; los búhos son sensibles a las molestias repetidas, sobre todo en época de cría. Observa desde lejos, evita reclamos sonoros cerca de nidos y deja egagrópilas y plumas donde las encontraste.

### Solución de problemas
Si la página se ve sin estilos, recarga forzando la actualización. Si tu registro parece haber desaparecido, comprueba que estás en el mismo perfil del navegador: el almacenamiento local es por navegador. Para verificar el repositorio, ejecuta `node tests/run.mjs`; comprueba archivos, paridad trilingüe y los seis datos, preguntas y especies.
