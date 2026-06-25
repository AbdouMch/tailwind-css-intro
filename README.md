# Learn Tailwind CSS

This repo is created alongside my learning Tailwind CSS on Scrimba

## Units

- Fixed units : 1 unit = 0.25rem = 4px (if default browser settings)

| class | Properties      |
|-------|-----------------|
| w-0   | width: 0;       |
| h-1   | heigth: 0.25rem |
| h-4   | height: 1rem    |

- Relative & Viewport units: Elements are scaled relative to their parents or the viewport

| class    | Properties     |
|----------|----------------|
| w-1/2    | height: 50%    |
| h-3/5    | height: 60%    |
| w-screen | width: 100vw;  |
| h-screen | height: 100vw; |

## Colors

- Docs : https://tailwindcss.com/docs/colors
- Tailwind offers a full palette of colors with shades that range from 50 to 950. 50 is the lightest and 950 is the
  darkest.

| class                   | properties                             |
|-------------------------|----------------------------------------|
| bg-{color}-{shade}      | background-color: {color}              |
| text-{color}-{shade}    | color: {color}                         |
| {text/bg}-{black/white} | black and white doesn't come in shades |

- To check if the colors are aligned to the accessibility standards, use https://webaim.org/resources/contrastchecker/
  or https://coolors.co/contrast-checker/

## Paddings & Margins

| class           | properties                                  |
|-----------------|---------------------------------------------|
| p-{value}       | padding: {value}                            |
| m-{value}       | margin: {value}                             |
| p{side}-{value} | padding-{side}: {value}                     |
| m{side}-{value} | margin-{side}: {value}                      |
| mx-{value}      | margin-left: {value}; margin-right: {value} |
| my-{value}      | margin-top: {value}; margin-bottom: {value} |
| m-auto          | margin: auto                                |
| mx-auto         | margin-left: auto; margin-right: auto;      |
| my-auto         | margin-top: auto; margin-bottom: auto;      |

- 1 unit = 0.25rem
- side could be: t for top, r for right, b for bottom, l for left

## Typography & Text Styles

- Font family :
    - class="font-{family}"

| family | properties                                        |
|--------|---------------------------------------------------|
| sans   | font-family: [Tailwind's sans-serif fonst stack]; |
| serif  | font-family: [Tailwind's serif fonst stack];      |
| mono   | font-family: [Tailwind's mono fonst stack];       |

- Font style:
    - class="italic"
    - class="not-italic"

- Font weight:
    - class="font-{weight}"

| weight     | properties        |
|------------|-------------------|
| thin       | font-weight: 100; |
| extralight | font-weight: 200; |
| light      | font-weight: 300; |
| normal     | font-weight: 400; |
| medium     | font-weight: 500; |
| semibold   | font-weight: 600; |
| bold       | font-weight: 700; |
| extrabold  | font-weight: 800; |
| black      | font-weight: 900; |

- Text align:
    - class="text-{side}"

| side    | properties           |
|---------|----------------------|
| left    | text-align: left;    |
| right   | text-align: right;   |
| center  | text-align: center;  |
| justify | text-align: justify; |
| start   | text-align: start;   |
| end     | text-align: end;     |

- Font size:
    - class="text-{size}"

| size | properties                                 |
|------|--------------------------------------------|
| xs   | font-size: 0.75rem; line-height: 1rem;     |
| sm   | font-size: 0.875rem; line-height: 1.25rem; |
| base | font-size: 1rem; line-height: 1.5rem;      |
| lg   | font-size: 1.125rem; line-height: 1.75rem; |
| xl   | font-size: 1.25rem; line-height: 1.75rem;  |
| 2xl  | font-size: 1.5rem; line-height: 2rem;      |
| 3xl  | font-size: 1.875rem; line-height: 2.25rem; |
| 3xl  | font-size: 1.875rem; line-height: 2.25rem; |

check the docs for more sizes https://tailwindcss.com/docs/font-size

- Text decoration:
    - class="underline"
    - class="line-through"
    - class="no-underline"

- Text transform:
    - class="uppercase"
    - class="lowercase"
    - class="capitalize"
    - class="normal-case"

- Letter spacing:
    - class="tracking-{value}"

| value   | properties                |
|---------|---------------------------|
| tighter | letter-spacing: -0.05em;  |
| tight   | letter-spacing: -0.025em; |
| normal  | letter-spacing: 0em;      |
| wide    | letter-spacing: 0.025em;  |
| wider   | letter-spacing: 0.05em;   |
| widest  | letter-spacing: 0.1em;    |

- Line height:
    - class="leading-{value}"

| value   | properties          |
|---------|---------------------|
| none    | line-height: 1;     |
| tight   | line-height: 1.25;  |
| snug    | line-height: 1.375; |
| normal  | line-height: 1.5;   |
| relaxed | line-height: 1.625; |
| loose   | line-height: 2;     |
| 4       | line-height: 1rem;  |

You can also Tailwind's units (3-10) for line-height.

- Line clamp:
    - class="line-clamp-{value}", used to truncate text with an ellipsis. 1 line by default.

| value | properties                                                                                                      |
|-------|-----------------------------------------------------------------------------------------------------------------|
| [1-6] | overflow:  hidden;<br/> display: -webkit-box;<br/>-webkit-box-orient: vertical;<br/>-webkit-line-clamp: {value} |
| none  | overflow:  visible;<br/> display: block;<br/>-webkit-box-orient: horizontal;<br/>-webkit-line-clamp: none       |

## Display & Positioning

- Display:
    - class="block"
    - class="inline-block"
    - class="inline"
    - class="hidden"
    - class="flex"
    - class="inline-flex"
    - class="table"
    - class="inline-table"
    - class="table-caption"

- Position & Placement:
    - class="absolute"
    - class="relative"
    - class="sticky"
    - class="static"
    - class="fixed"
    - class="top-{value}"
    - class="right-{value}"
    - class="bottom-{value}"
    - class="left-{value}"
    - class="z-{value}"
      value could be:
    - Tailwind's units
    - auto
    - relative unit: 1/4, 1/2, full, ... etc

## Flexbox:

- To make any container a flexbox container, add the flex class to it. `class="flex"`
- flex direction:
    - class="flex-{direction}"

| direction   | properties                      |
|-------------|---------------------------------|
| row         | flex-direction: row;            |
| row-reverse | flex-direction: row-reverse;    |
| col         | flex-direction: column;         |
| col-reverse | flex-direction: column-reverse; |

- flex wrap:
    - class="flex-{value}"

| value        | properties               |
|--------------|--------------------------|
| wrap         | flex-wrap: wrap;         |
| wrap-reverse | flex-wrap: wrap-reverse; |
| nowrap       | flex-wrap: nowrap;       |

- flex justify content: align along the main axis
    - class="justify-{value}"

| value   | properties                      |
|---------|---------------------------------|
| normal  | justify-content: normal;        |
| start   | justify-content: flex-start;    | 
| end     | justify-content: flex-end;      | 
| center  | justify-content: center;        |   
| between | justify-content: space-between; |   
| around  | justify-content: space-around;  |   
| evenly  | justify-content: space-evenly;  |   
| stretch | justify-content: stretch;       |   

- flex align items: align along the cross axis.
    - class="items-{value}"

| value    | properties               |  
|----------|--------------------------|
| start    | align-items: flex-start; |
| end      | align-items: flex-end;   |
| center   | align-items: center;     |
| baselien | align-items: baseline;   |
| stretch  | align-items: stretch;    |

- Gap: to add space between items, use the gap-{size} classes.
    - class="gap-{size}"
    - class="gap-x-{size}"
    - class="gap-y-{size}"

- Flex grow:

| class  | properties    |
|--------|---------------|
| grow   | flex-grow: 1; |
| grow-0 | flex-grow: 0; |

## Borders

- border width class="border-{value}"

| value  | properties         |
|--------|--------------------|
| 0      | border-width: 0px; |
| 2      | border-width: 2px; |
| 4      | border-width: 4px; |
| 8      | border-width: 8px; |
| border | border-width: 1px; |

- border color class="border-{color}-{shade}"
- To target a specific side of the border, use the border-{side}-{color}-{shade} for color, and border-{side}-{width}
  for width.
- For border radius, use the rounded-{size} classes.

| size | properties               |
|------|--------------------------|
| none | border-radius: 0rem;     |
| sm   | border-radius: 0.125rem; |
| md   | border-radius: 0.375rem; |
| lg   | border-radius: 0.5rem;   |
| xl   | border-radius: 0.75rem;  |
| 2xl  | border-radius: 1rem;     |
| 3xl  | border-radius: 1.5rem;   |
| full | border-radius: 9999px;   |

- to target a specific corner, use the rounded-{corner}-{size} classes.

| corner | meaning      |
|--------|--------------|
| tl     | top left     |
| tr     | top right    |
| bl     | bottom left  |
| bt     | bottom right |
| t      | top          |
| b      | bottom       |
| r      | right        |
| l      | left         |

- border style use the border-{style} classes.

| style  | properties            |
|--------|-----------------------|
| solid  | border-style: solid;  |
| dashed | border-style: dashed; |
| dotted | border-style: dotted; |
| double | border-style: double; |
| hidden | border-style: hidden; |
| none   | border-style: none;   |

## Shadwo

- to add a default shadow use the class="shadow". This will apply the properties
  `box-shadow: 0 1px 3px 0 rgb(0 0 0 /0.1), 0 1px 2px -1px rgb(0 0 0 / 0.1);`
- shadow class="shadow-{value}"

| value | properties                                                                     |
|-------|--------------------------------------------------------------------------------|
| sm    | box-shadow: 0 1px 2px rgb(0 0 0 /0.05);                                        |
| lg    | box-shadow: 0 10px 15px -3px rgb(0 0 0 /0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1); |
| 2xl   | box-shadow: 0 25px 50px -12px rgb(0 0 0 /0.25);                                |

## Screen Readers

| class       | properties                                                                                                                                                                             |
|-------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| sr-only     | position: absolute;<br/>width: 1px;<br/>height: 1px;<br/>padding: 0;<br/>margin: -1px;<br/>overflow: hidden;<br/>clip: rect(0, 0, 0, 0);<br/>white-space: nowrap;<br/>border-width: 0; |
| not-sr-only | position: static;<br/>width: auto;<br/>height: auto;<br/>padding: 0;<br/>margin: 0;<br/>overflow: visible;<br/>clip: auto;<br/>white-space: normal;                                    |

## Modifiers

- To apply some styles to a specific element, on a specific state, use the class="{modifier}:{class}"

| modifier    | pseudo-class    |
|-------------|-----------------|
| howver      | :hover          |
| focus       | :focus          |
| first       | :first-child    |
| odd         | :nth-child(odd) |
| before      | ::before        |
| after       | ::after         |
| placeholder | ::placeholder   |
| marker      | ::marker        |

## Responsiveness

- Breakpoint Prefixes:
    - to apply styles to a specific breakpoint, use the class="{prefix}:{class}"

| prefix | css equivalent                  |
|--------|---------------------------------|
| sm     | @media (min-width: 640px){...}  |
| md     | @media (min-width: 768px){...}  |
| lg     | @media (min-width: 1024px){...} |
| xl     | @media (min-width: 1280px){...} |
| 2xl    | @media (min-width: 1536px){...} |
