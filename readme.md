# PFO 2 - Prompt Engineering en Agentes de IA

- Autora: Ajhuacho Choque Karina
- Institucion: IFTS N.°29
- Materia: Desarrollo de Sistemas Web (Front End)

Despliegue en Vercel: https://pfo-2-front-end-nine.vercel.app/

---

## Tematica del prompt

### Ruva - Pagina web para empresa constructora

Las paginas web para la constructora Ruva fueron creadas con dos agentes IA, siguiendo la consigna y restricciones de la catedra. 

### Agentes utilizados y modelos

| # |   Agente  |   Modelo   |
|---|-----------|------------|
| 1 | DeepSeek  |    V3      |
| 2 | Claude IA | Sonnet-4.6 |


### Prompt utilizado

Sos un Ingeniero de software Frontend Senior experto en UX/UI y maquetación web limpia, moderna y responsiva.
Contexto: Necesito crear de forma completamente autónoma una Landing Page para una empresa constructora llamada “Ruva”. El diseño debe ser moderno, con una paleta de colores profesional: 
Uso: Primario, Color: negro suave, Hex: #111827;
Uso: Secundario, color: Gris Piedra, Hex: #6B7280;
Uso: Acento, color: Arena, Hex: #D6C6A8;
Uso: Fondo, color: Blanco cálido, Hex: #FAFAF9;
Uso: Texto, color: Gris oscuro, Hex: #374151.
Tipografia limpia (como inter y Montserrat) y espaciados amplios (componentes que respiren).

Requisitos técnicos:
-	Usa HTML5 semantico, css3 moderno (podes usar flexbox/grid o framework css como tailwind si esta disponible en tu entorno) y javascript vainilla si es necesario para interactuar.
-	Imagenes (todas de Pexels, licencia libre, sin atribución requerida)
-	No uses librerías externas que requieran configuraciones complejas de backend. Todo debe funcionar del lado del cliente.
-	El diseño debe ser 100% responsivo (mobile-first), viéndose perfecto tanto en celulares como en computadoras de escritorio.

Estructura obligatoria de la Landing Page (crear todas las secciones en el mismo archivo o estructura indexada):
-	Cabecera (Header con menú de navegación).
-	Hero Section (Sección principal).
-	Sobre Nosotros (Descripción)
-	Sección de Servicios (cards)
-	Sección proyectos
-	Testimonios o Reseñas de clientes.
-	Formulario de contacto (Maquetado visual).
-	Pie de página (Footer) con enlaces a redes sociales.
-	Incluir un link llamado portada en el navbar

---

## Capturas de pantalla  

### Portada

Contiene acceso directo al prompt con indicaciones, landing page creada con agente 1 y landing page creada con agente 2.

![alt text](image.png)

### Landing Page - Agente 1 - DeepSeek V-3

![alt text](image-1.png)

### Landing Page - Agente 2 - Claude IA Sonnet 4.6

![alt text](image-2.png)


