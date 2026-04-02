# Demo Design Contract

## Overview

This document defines the visual contract for building product demos with a dark, precise, compact, and operational interface language.
It is not a product interaction spec, a workflow spec, or a substitute for detailed feature design.

Use this document to keep demo output visually consistent across screens, modules, and agent runs.
The goal is to make demos feel controlled, information-dense, and visually disciplined.

## Color System

### Semantic summary

- `Neutral` is the structural backbone for backgrounds, surfaces, borders, dividers, and text hierarchy.
- `Brand` is the main positive system color. Use it for primary actions and high-value positive emphasis.
- `Calm` is a secondary cool-toned channel. Use it for quiet supporting surfaces and content grouping, not for primary calls to action.
- `Active` is reserved for interaction feedback such as focus, selection, links, active states, and live trace cues.
- `Selected` is used for text-selection style backgrounds and interaction traces.
- `Emphasize` is the warning and destructive channel.
- `Gold` is the important annotation channel. Use it for valuable metadata and highlighted rules, not as a substitute for warning.
- `Theme Colors` are for content differentiation only. They are not part of the default UI backbone.

### Exact tokens

#### Neutral


| Token         | Value     | Usage                                                       |
| ------------- | --------- | ----------------------------------------------------------- |
| `Neutral 000` | `#FFFFFF` | max contrast foreground on dark surfaces when needed        |
| `Neutral 100` | `#FAFAFA` | large title color                                           |
| `Neutral 200` | `#EEEEEE` | outlined button text and icon color                         |
| `Neutral 300` | `#E2E2E2` | primary readable text, summaries, abstract information      |
| `Neutral 400` | `#BABABA` | interactive body text such as links or supporting emphasis  |
| `Neutral 500` | `#9D9D9D` | default non-interactive body text                           |
| `Neutral 600` | `#7F7F7F` | metadata and annotations                                    |
| `Neutral 700` | `#636363` | borders, dividers, control outlines, tool limits            |
| `Neutral 800` | `#333333` | level-3 background, focused state surfaces                  |
| `Neutral 850` | `#2A2A2A` | level-2 background, tags, secondary buttons, hover surfaces |
| `Neutral 900` | `#222222` | level-1 background, main card and component surfaces        |
| `Neutral 950` | `#181818` | global page background                                      |


#### Brand


| Token       | Value     | Usage                                                                     |
| ----------- | --------- | ------------------------------------------------------------------------- |
| `Brand 800` | `#299D7C` | main brand color, key numbering, primary actions, important positive text |


#### Brand alpha


| Token          | Value                     | Usage                               |
| -------------- | ------------------------- | ----------------------------------- |
| `Brand 800 08` | `rgba(41, 157, 124, 0.8)` | strong pressed or dense brand layer |
| `Brand 800 06` | `rgba(41, 157, 124, 0.6)` | hover or medium brand surface       |
| `Brand 800 04` | `rgba(41, 157, 124, 0.4)` | soft brand emphasis                 |
| `Brand 800 02` | `rgba(41, 157, 124, 0.2)` | subtle brand background             |


#### Calm


| Token      | Value     | Usage                                       |
| ---------- | --------- | ------------------------------------------- |
| `Calm 100` | `#EDF9FB` | system tag background                       |
| `Calm 700` | `#12556C` | video or sequence-related dark calm surface |


#### Interaction and selection


| Token                 | Value                    | Usage                                                                            |
| --------------------- | ------------------------ | -------------------------------------------------------------------------------- |
| `Active`              | `#007AFF`                | focus rings, active state, links, selected text, underline, interaction feedback |
| `Active background`   | `rgba(0, 122, 255, 0.3)` | playback or jump-target highlight background                                     |
| `Selected background` | `rgba(34, 43, 89, 0.6)`  | text-selection background                                                        |


#### Emphasize


| Token                      | Value                    | Usage                                  |
| -------------------------- | ------------------------ | -------------------------------------- |
| `Emphasize 700`            | `#FF3B30`                | destructive or high-risk text emphasis |
| `Emphasize 600`            | `#C93A3A`                | warning text and warning button fill   |
| `Emphasize 600 Background` | `rgba(201, 58, 58, 0.3)` | warning text-button background         |


#### Gold


| Token         | Value                     | Usage                                                        |
| ------------- | ------------------------- | ------------------------------------------------------------ |
| `Gold 100`    | `#FEF5D9`                 | light important annotation surface                           |
| `Gold 500`    | `#D3A51A`                 | important annotations, highlighted rules, key metadata       |
| `Gold 500 04` | `rgba(211, 165, 26, 0.4)` | important annotation background or selected importance layer |


#### High-Saturation Theme Colors


| Token    | Value     | Usage                                                                                 |
| -------- | --------- | ------------------------------------------------------------------------------------- |
| `Cyan`   | `#1CC6E0` | high-saturation theme color; generally avoid unless the scene explicitly calls for it |
| `Green`  | `#7EAD00` | high-saturation theme color; generally avoid unless the scene explicitly calls for it |
| `Yellow` | `#FFC211` | high-saturation theme color; generally avoid unless the scene explicitly calls for it |
| `Orange` | `#FF5D05` | high-saturation theme color; generally avoid unless the scene explicitly calls for it |
| `Purple` | `#6C1AD5` | high-saturation theme color; generally avoid unless the scene explicitly calls for it |


#### Low-Saturation Theme Colors


| Token                | Value     | Usage                                                                     |
| -------------------- | --------- | ------------------------------------------------------------------------- |
| `Hatoba Murasaki`    | `#5F5A71` | low-saturation theme color for system-assigned category or grouping color |
| `Sabiseiji`          | `#73A599` | low-saturation theme color for system-assigned category or grouping color |
| `Yanagisusutake Cya` | `#727B50` | low-saturation theme color for system-assigned category or grouping color |
| `Karekusak`          | `#E6B04C` | low-saturation theme color for system-assigned category or grouping color |
| `Sekichiku`          | `#DD9392` | low-saturation theme color for system-assigned category or grouping color |
| `Souh`               | `#9D3A3E` | low-saturation theme color for system-assigned category or grouping color |
| `Ochikuri`           | `#8A6C5C` | low-saturation theme color for system-assigned category or grouping color |
| `Ensyu Nezumi`       | `#A7927F` | low-saturation theme color for system-assigned category or grouping color |


### Default surface mapping

- Global background: `Neutral 950`
- Primary component surface: `Neutral 900`
- Secondary surface and hover surface: `Neutral 850`
- Focused or elevated contrast surface: `Neutral 800`
- Border and divider: `Neutral 700`
- Primary readable text: `Neutral 300`
- Secondary text: `Neutral 500`
- Metadata and low-priority annotation: `Neutral 600`

### Color rules

- Keep most screens neutral-first.
- Use `Brand 800` for the most important positive actions, not for general decoration.
- Use `Active` for focus and live interaction feedback, not as a brand replacement.
- Use `Gold` for important annotations and value signals, not for warnings.
- Use `Theme Colors` only when content categories need separation.
- Avoid using more than one accent family heavily in the same local component unless the meaning is clear.
- Only use brand color for product-core or page-core content and actions.
- The highest contrast does not always have to be Brand. It can come from the brightest Neutral, Brand, or another semantic color, as long as it follows hierarchy.
- Subordinate content must stay lower in visible contrast than the content it belongs to.
- Semantic state should use semantic color before brand color.
- For non-core highlighted actions, prefer a stronger neutral surface before using brand fill.
- When a parent surface is the only dominant content surface on the page, start its hierarchy from `Neutral 950`.

## Typography System

### Font family

- Primary family: `Alibaba PuHuiTi 3.0`

### Line-height modes

- Relaxed reading mode: `200%`
- Compact UI mode: `150%`

### Type roles


| Role                   | Style                | Weight  | Size   | Line-height | Usage                                   |
| ---------------------- | -------------------- | ------- | ------ | ----------- | --------------------------------------- |
| `Hero`                 | `Content/Hero`       | Regular | `32px` | `200%`      | very large title                        |
| `Headline`             | `Content/Headline`   | Regular | `22px` | `200%`      | module or cluster heading               |
| `Title`                | `Content/Title`      | Regular | `18px` | `200%`      | report and panel heading                |
| `Body Thin`            | `Content/Body(T)`    | Thin    | `14px` | `200%`      | highlighted explanatory copy            |
| `Body Light`           | `Content/body(L)`    | Light   | `14px` | `200%`      | standard body copy and summaries        |
| `Body Default`         | `Content/Body(D)`    | Regular | `14px` | `200%`      | default readable body copy              |
| `Body Bold`            | `Content/Body(B)`    | Bold    | `14px` | `200%`      | selected list items and strong emphasis |
| `Body Thin Compact`    | `Content/Body(T-T)`  | Thin    | `14px` | `150%`      | compact explanatory copy                |
| `Body Light Compact`   | `Content/body(L-T)`  | Light   | `14px` | `150%`      | compact secondary text                  |
| `Body Default Compact` | `Content/Body(D-T)`  | Regular | `14px` | `150%`      | compact default body text               |
| `Body Bold Compact`    | `Content/Body(B-T)`  | Bold    | `14px` | `150%`      | compact emphasis                        |
| `Caption Strong`       | `Content/Caption(B)` | Black   | `12px` | `150%`      | key annotations, numeric tags           |
| `Caption Default`      | `Content/Caption(L)` | Regular | `12px` | `150%`      | helper text and secondary annotation    |


### Button text roles


| Role                   | Style                    | Weight  | Size   | Line-height | Decoration |
| ---------------------- | ------------------------ | ------- | ------ | ----------- | ---------- |
| `Button L Default`     | `Button-L/Button-L`      | Regular | `14px` | `200%`      | none       |
| `Button L Strong`      | `Button-L/Button-L(B)`   | Bold    | `14px` | `200%`      | none       |
| `Button L Link`        | `Button-L/Button-L(L)`   | Regular | `14px` | `200%`      | underline  |
| `Button L Strong Link` | `Button-L/Button-L(B-L)` | Bold    | `14px` | `200%`      | underline  |
| `Button S Default`     | `Button S/Button-S(D)`   | Regular | `12px` | `150%`      | none       |
| `Button S Strong`      | `Button S/Button-S(B)`   | Bold    | `12px` | `150%`      | none       |
| `Button S Link`        | `Button S/Button-S(D_L)` | Regular | `12px` | `150%`      | underline  |
| `Button S Strong Link` | `Button S/Button-S(B_L)` | Bold    | `12px` | `150%`      | underline  |


### Typography rules

- Keep the hierarchy narrow. Most UI text should stay within `14px` and `12px`.
- Prefer one family and disciplined weight changes over mixing fonts.
- Use bold or black only when the information hierarchy truly requires it.
- Default to compact clarity, not editorial looseness.

## Layout Density

### Spacing scale


| Token     | Value  | Usage                                                              |
| --------- | ------ | ------------------------------------------------------------------ |
| `Level 1` | `3px`  | tag padding, tiny icon-to-text spacing                             |
| `Level 2` | `6px`  | text spacing, small button padding, compact top and bottom padding |
| `Level 3` | `12px` | standard internal padding and default component spacing            |
| `Level 4` | `24px` | component gap and content-block separation                         |
| `Level 5` | `48px` | section split                                                      |
| `Level 6` | `72px` | page-level major split                                             |


### Density rules

- `12px` is the practical default spacing unit.
- `24px` is the default structural gap between sibling blocks.
- Use compact control density by default.
- Respect a minimum hit area of `24px x 24px` for clickable controls.
- Prefer structured panel rhythm over oversized whitespace.

## Shape, Border, Elevation, and State

### Radius scale


| Token    | Value  | Usage                                    |
| -------- | ------ | ---------------------------------------- |
| `none`   | `0px`  | plain wrapping containers                |
| `Small`  | `6px`  | small widgets                            |
| `Medium` | `12px` | standard cards, buttons, regular dialogs |
| `Large`  | `24px` | large floating layers and major dialogs  |
| `Circle` | `50%`  | icon buttons and pill tags               |


### Border and elevation rules

- Default border: `1px` using `Neutral 700`
- Default depth language: surface contrast first, border second, shadow last
- System floating shadow: `0 9px 25px rgba(24, 24, 24, 1)`

### Selected shadows


| Style                     | Value                                 | Usage                           |
| ------------------------- | ------------------------------------- | ------------------------------- |
| `Selected Shadow (Blue)`  | `0 0 0 3.5px rgba(0, 122, 255, 0.3)`  | active selection and focus glow |
| `Selected Shadow (Gold)`  | `0 0 0 3.5px rgba(211, 165, 26, 0.4)` | highlighted importance          |
| `Selected Shadow (Error)` | `0 0 0 3.5px rgba(201, 58, 58, 0.3)`  | warning or error selection      |
| `Selected Shadow (Gray)`  | `0 0 0 3.5px rgba(99, 99, 99, 0.5)`   | muted selected outline          |


### State rules

- Model state explicitly with at least `default`, `hover`, `focused`, `pressed`, `selected`, and `disabled` when relevant.
- Use `Active` and the blue selected shadow for live interaction feedback.
- Use `Emphasize` for risk, destructive actions, and validation issues.
- Use `Gold` for high-value annotation states, not general UI focus.
- Avoid decorative shadows, glassmorphism, and soft consumer-style glow.

## Structure and Grouping

- Think in parent, child, parallel, and attached relationships before designing the surface.
- Use as few regions as possible to solve the task clearly.
- Keep actions close to the information, state, or row they depend on.
- Do not split one logic block into unrelated visual blocks unless the separation improves the task.
- Do not add titles or helper copy to modules that are already obvious from their content, actions, or position in the layout.
- Reduce repetition across labels, titles, and controls whenever one clear expression is already enough.

## Surfaces, Cards, Stroke, and Separation

- Build structure with spacing, padding, grouping, and surface progression before reaching for stroke.
- Use cards only when a distinct container meaningfully changes containment, state, or interaction behavior.
- Do not split one parent work surface into multiple cards when spacing inside the same surface is already enough.
- Stroke is not a default structural tool.
- Overusing stroke and cards does not create order. It creates visual noise and continuous visual flicker.
- Do not stack multiple structural separators in the same local area.
- Use divider, card, and stroke only when they add meaning rather than extra visual noise.

## Buttons and Actions

### Pill Button

- Use pill buttons for major system-level actions and the most critical actions.
- Use them in global-level controls, critical modal confirmation, and top-level system operations.
- This is the highest-weight button language and should remain limited in quantity.

### Action Button

- Use action buttons for ordinary actions.
- The default action-button form is ghost.
- In dense information environments or input-heavy contexts, action buttons may gain a filled surface.
- Even in those cases, do not add stroke as a crutch.

### Text Button

- Use text buttons for lighter actions inside textual or informational environments.
- Text buttons should interfere with reading rhythm as little as possible.

### Icon, Text, and Icon + Text

- Use icon-only actions when the icon already communicates the meaning clearly.
- Use text when the action needs verbal clarity more than rapid scanning.
- Use icon + text only for important actions that need both quick scanning and explicit meaning.

### Semantic Group Consistency

- Keep button styling consistent within the same semantic group.
- A larger module may contain more than one button language only when it is clearly divided into different functional groups.
- Do not mix multiple button languages inside one small local group.
- Within one semantic group, using the same button style with different colors is allowed.
- Color variation within one group should remain limited to two routes: one emphasis color and the rest neutral.
- Selected state should be expressed through the correct state treatment, not substituted with unrelated emphasis styles.

