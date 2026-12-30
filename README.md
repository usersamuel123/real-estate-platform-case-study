# Real estate platform

**02 / Product design · multi-page web prototype**

> A property-discovery experience, a visual configuration concept and an administrative workspace, explored as one coherent digital product.

**Author:** Samuele Giovanni Lana  
**Scope:** UI/UX design, frontend implementation and interaction prototyping  
**Project stage:** Prototype · not an independently verified production deployment  
**Public materials:** Anonymized documentation and original illustrative reconstructions

## 01 / The public experience

![Anonymized illustrative reconstruction of a property-discovery website](assets/property-discovery.svg)

*Illustrative reconstruction for this portfolio, not an original screenshot. The fictional brand, property names and architectural vector artwork are newly created; they do not represent the original client or real listings.*

The central design challenge is to balance the atmosphere of an editorial real estate brand with a practical property search. Strong typography and imagery create the first impression; navigation and filters give users a clear route to a smaller, relevant set of properties.

### Discovery journey

| Moment | Interface objective | Design rationale |
| --- | --- | --- |
| Arrival | Establish the character of the brand and guide the first action. | A prominent hero and concise navigation separate discovery from marketing copy. |
| Browse | Narrow properties by relevant criteria. | A structured filter interface and property-grid layout encourage scanning and comparison. |
| Evaluate | Move from a listing to its detail view. | A separate detail screen accommodates richer information without overcrowding the listing page. |
| Enquire | Progress to a contact or enquiry path. | A distinct conversion route keeps the browsing experience separate from form completion. |

The reviewed prototype includes dedicated sales, rental, development, industrial, short-stay and premium property experiences. There are also separate pages for valuation, property publication, services and contact. **Twenty-seven HTML screens** were identified at the root of the original project.

### Visual language

- **Editorial hierarchy:** Display serif type paired with a neutral sans-serif interface, a restrained navigation treatment and prominent image-led compositions.
- **Distinct experiences:** The premium-property section uses a dark, warm-accented editorial treatment rather than simply repeating the general property listing.
- **Functional contrast:** Filters, cards and clear sections make the property list more scannable than an image-led landing page alone.
- **Responsive structure:** The HTML uses breakpoint-dependent grid and layout classes. Device-specific rendering and accessibility have not been independently tested.

## 02 / Configuration and management

![Anonymized illustrative reconstructions of the configuration and management concepts](assets/configuration-and-admin.svg)

*Original explanatory illustrations, not screenshots of the project. All figures, reference labels, interior imagery and records are synthetic examples used to explain the interface concepts.*

Two additional surfaces address different user needs.

### Configuration prototype

The configuration interface explores a visual preview alongside choices for styling and options. In this context, users need to compare a design direction quickly, understand the active selection and continue to a subsequent step.

The source review identified separate style-selection and option-selection handlers. This demonstrates client-side interaction logic at a prototype level. It does **not** establish a 3D rendering engine, live product availability, pricing integration or persisted customer selections.

### Administrative prototype

The administration design shifts from editorial storytelling to dense, task-oriented information. The original interface includes a sidebar, dashboard and distinct views for property records, enquiries, content and users. The reviewed JavaScript includes navigation/view-switching behavior.

The operational illustration deliberately uses a different, neutral workspace style and fictional records: the purpose of this surface is orientation and task completion, rather than selling the brand. No real business figures or customer data appear here.

## 03 / Information architecture

```mermaid
flowchart TD
    A[Public website] --> B[Property discovery]
    B --> C[Listing detail]
    C --> D[Enquiry and contact]
    A --> E[Configuration concept]
    A --> F[Private collection concept]
    A --> G[Service and valuation pages]
    H[Administrative prototype] --> I[Overview]
    H --> J[Properties and content]
    H --> K[Enquiries and users]
```

The public, configuration and management areas have distinct purposes. A common pattern of hierarchical navigation and reusable layout conventions keeps each experience understandable without forcing the same density or visual treatment on every screen.

## 04 / Engineering approach

| Layer | Evidence from the reviewed prototype |
| --- | --- |
| Page structure | Multiple HTML pages with explicit navigation and dedicated listing/detail screens. |
| Styling | CSS and Tailwind utility classes, with separate visual configurations for general, premium and administrative experiences. |
| Interaction | JavaScript menu behavior, property-list rendering/search, configuration selections and administrative view switching. |
| Administration | Dashboard and login interface prototypes; no verified production authentication or role-based access enforcement. |
| Data | Prototype interface logic only; no original payloads, database exports, live API access or deployment secrets are disclosed. |

This multi-page architecture allows a wide product surface to be explored without claiming the complexity of a deployed marketplace. The trade-off is that production maintainability would benefit from shared components, normalized domain data, clear state boundaries and tested navigation.

### Production-readiness priorities

If developing the prototype further, the sensible next steps would be:

1. Move recurring navigation, listing cards, filters and forms into a reusable component system.
2. Connect listings and enquiries to an authorized data layer with input validation and robust failure states.
3. Enforce server-side authentication and role-based permissions for administration.
4. Test navigation, keyboard accessibility, focus states, contrast and mobile layouts against representative scenarios.
5. Define measurable user flows before evaluating conversion, performance or adoption.

These are prospective engineering priorities, not claims of work already completed.

## 05 / Confidentiality and evidence

This is a deliberately public-safe portfolio case study. The source project was inspected locally in a read-only workflow to identify structure, styling conventions and feature areas. The visual assets in this repository were created separately as explanatory reconstructions and are **not** the original UI, original photography or an executable copy of the project.

- No original source files, exact brand identity, property inventory, personal information, contracts, photos or credentials are published.
- No live data, API endpoints, business metrics or production deployment are claimed.
- The prototype's original interaction behavior was identified from source, not validated through a running build.
- The diagrams and SVGs are self-contained portfolio illustrations with synthetic examples.

## Selected work

- [Photography portfolio](https://github.com/usersamuel123/photography-portfolio-case-study)
- [Real estate platform](https://github.com/usersamuel123/real-estate-platform-case-study)
- [Luxury property design](https://github.com/usersamuel123/luxury-property-design-case-study)
- [Salon appointment system](https://github.com/usersamuel123/salon-booking-case-study)
- [CRM workspace](https://github.com/usersamuel123/crm-workspace-case-study)

[View the complete selected-work portfolio →](https://github.com/usersamuel123/real-estate-platform-case-study/blob/main/PORTFOLIO.md)
