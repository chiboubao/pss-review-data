# Codebook v2.9 - uniqueness check after Round 9 (Nickerson ending condition: every characteristic unique): all 142 included reports coded

PSS systematic review, P3S4All. Version 2.9, 12 Nov 2026: v2.8 revised with Reviewer 2's uniqueness check (section "Uniqueness check and how v2.9 applies it" below): 38 classes, 269 attributes (pair price, price alternatives, Product state and Operator state removed; Process state and Resource state added), 28 relation types, 1080 relations (unchanged). Version 2.8, 9 Nov 2026: vocabulary v2.7 (38 classes) revised with the last 22 papers (Round 9) and Reviewer 2's review (row checks, Reviewer 2 decisions #1-#8, new-code review, class-to-evidence check; reviewed workbook of 9 Nov 2026). 38 classes (no new class, seventh iteration running), 271 attributes, 28 relation types, 1080 relations (937 between classes, 143 to itself; 124 new in v2.8). Final consolidation over the 142 reports comes next.

Notation. Reviewer 1 extracted and coded all reports; Reviewer 2 checked every row of the pilot, then a random 20% of the rows of each report plus every row that proposed a new code, and took the decisions listed below. In the attribute tables, the column "papers (pilot + R2 + ... + R9)" gives the number of papers per extraction round (pilot, Round 2 to Round 9). Row identifiers such as V0749-A41 give the report (V0749) and the row (A = attribute, O = object, R = relation).

Counts: "papers" = pilot (10) + Round 2 (10) + Round 3 (10) + Round 4 (10) + Round 5 (20) + Round 6 (20) + Round 7 (20) + Round 8 (20) + Round 9 (22) papers whose own-model rows give the class, attribute or relation. Attribute ids of v2.7 are kept.

## How to code (layer 2)

- Every object gets a **class** (K code) and a **match** type, or `NEW` with a proposed name and definition.
- Every attribute gets the **attribute id** of its class when meaning and value type agree, or `NEW:<short name>`; reuse the names of the waiting NEW codes listed at the end. One code = one value type.
- Every relation gets a **relation type**; the class pair follows from the classes of its two objects.
- Layer 1 (the author's term) is never changed by layer 2.

## Rules added at the uniqueness check (v2.9, 12 Nov 2026)

- **States (replaces the Round 9 rule).** PSS element (K08) is the parent of Product, Service and Infrastructure only; Process and Resource are not kinds of PSS element and do not inherit its state. K08.a12 state (state machine) = state of a product, service or infrastructure element (the former K09.a04 Product state is K08.a12, inherited); K28.a22 state = state of a process / activity (not ready, in progress, finished; off / on); K33.a08 state = state of a resource (idle, busy), inherited by Operator (former K34.a04); K24.a03 = state of a business unit.
- **Service quality level vs service level.** K11.a22 service quality level (scalar) = how well a service is delivered (score 0-1, %, stars, the qualities measured in an SLA); K11.a27 service level (ordinal) = the grade of service offered (basic / advanced, high / medium / low, guaranteed reactivity 24 h / 48 h).
- **Activity type vs blueprint area.** K28.a02 activity type = what the activity does (manufacturing, logistics, use, end of life, support); K28.a05 blueprint area (renamed from activity area type) = where the activity sits relative to the customer (customer, onstage / front office, backstage / back office, support). A row that mixes the two axes is split.
- **Properties of a pairing and value domains are not attributes.** The price of a product-module + service-module pair is the condition of the PAIRING_VALUE relation (rule v3.7); the set of candidate prices is the value domain of K08.a09 price.
- **Availability.** K21.a01 availability (boolean, renamed from capacity, same id) = whether a member firm or provider can take the load at the expected time; K33.a07 capacity (scalar) = how much a resource can process.
- **Competences held** has one definition for K21.a14 and K24.a01: the competences (know-how, skills) held by the firm or by one of its business units.
- **Function classifications.** There is no function kind code: what carries a function (product, service, human) is the REALISATION relation; V0984 (interaction / adaptation / technical: what the function deals with) and V0532 (support / requirements fulfilment / knowledge feedback: role of the function in the PSS) are two single-source codes, function domain and function role; V0565 f_Funv / f_Motv / f_Actv are element types of a notation (meta-model rule), not values.
- **CONSTRAINS, INFLUENCE, SUPPORT.** CONSTRAINS = a limit that is respected or violated (threshold, regulation, compatibility rule); INFLUENCE = a graded effect, possibly signed; SUPPORT = the target uses the source in order to work. OTHER (is linked to) is the fallback when no type fits; INTERACTION is a two-way exchange between two elements.

## Rules added at the end of Round 9

- **New codes (decisions #1, #2, #4).** K16.a06 architecture layer (enum, open list of layer names), K24.a05 dispatching rule (enum: FCFS, EDD, SPT, CR, SRPT, ...), K08.a19 newness (enum: existing, available elsewhere, new), K09.a53 size (scalar), K27.a10 Kano category (enum: basic / must-be, performance, excitement / attractive, indifferent, reverse; features take it through the requirement they meet), K11.a28 degree of automation (enum: manual, semi-automated, automated).
- ~~**States.** The state of a process / activity (off, on, finished) or of a resource (idle, busy) is K08.a12 state, inherited; K34.a04 for personnel (decision #1, Reviewer 2 checks V0691).~~ Superseded in v2.9: see the uniqueness check rules.
- **PSS mode** (product-, use-, result-oriented) is a value of K01.a01 on the PSS, not an object (Reviewer 2 check V0486-O2).
- **Layered frameworks and architectures** are descriptions: Data / knowledge kind of + REPRESENTS the PSS; the layers take K16.a06 (Reviewer 2 check V0846-R01).
- **Modelling categories** that group heterogeneous classes (V0924 Organizational element) are not targets of is_a links: drop the is_a, keep the role links (decision #5, meta-model rule v3.7).
- **Counts of bound elements** (one equipment per UI node, at least one sensor) are multiplicities of the relations, not attributes (V0148-A04). **Results of an analysis** (DEMATEL centrality, causality) are Parameters (V0128-A02).
- **Reserved relation types.** EVALUATION only from a Performance indicator; DETERMINES only for the broker determining the Demand; ACTS_ON for infrastructure that captures data; an evolution between kinds of PSS is OTHER with the condition (V1034-R12, V0846-R07, R11, V0128-R01, R02); a BFO is_a across Service / Data is OTHER (V0299-R55); "PSS has role" = offering has part Role (V0299-R04).
- **Risk (decision #3).** No risk code yet: V1200 risk classification (dimensions) and V0479 risk category (smartness, interoperability, behaviour, profitability) wait as two codes with different value sets.
- **Lineages (decision #7).** Jiang P. (Xi'an Jiaotong): V0148, V0486, V1069. Boucher (Mines Saint-Etienne): V0615, V0532, V0479. Zaifang Zhang / Ostrosi: V0563, V0691. Komoto / Tomiyama: V1009, V1034 (with V1014, V0348 for the Tomiyama service model). Ming: V0128 with V0365, V1200, V0305. Service CAD: V0766 with V1014, V1019, V1005 (for function parameters; its newness code is independent of V0972). Krcmar (TUM): V1068 with V0859.

## Rules added at the end of Round 8

- **No class for meta-model constructs (decision #1).** Reified relationships of PSS definition schemes (V1317 item_relationship; V0859 Edge) are not classes: code their kinds as relation types (composition / inclusion -> COMPOSITION; inheritance -> SPECIALISATION; connection / chronologic -> PREREQUISITE or FLOW; causal -> TRIGGER or INFLUENCE; referential -> OTHER; substitution -> Element group (K13) with XOR). That relations can point to relations (substitution, tracelinks) is a finding for the paper and the interoperability track.
- **New codes (decisions #2, #4).** K08.a18 discipline (enum), K09.a52 reliability (scalar), K28.a21 routing pattern (enum: sequence, parallel / concurrent, choice / selective, synchronisation), K40.a08 data format (text; rows on Flow or Actor take this K40 code).
- **Function kind (decision #3)** stays waiting: interaction / adaptation / technical (V0984), product function / functional service / non-functional service (V0718) and function type (V0565) are three value sets.
- **Lineages (decision #5).** G-SCOP: V0973, V0984, V1058 (design buckles, from Maussang et al.). Zhu / Gao: V1032, V1028, V1144, V0718. Ming group: V0365, V1200, V0305. Qu / Huang: V0620, V1069 (one group). Earlier lineages as in Round 7.
- **Variable components** (offered in variants) -> Element group (K13) with COMPOSITION to its variants, XOR in the condition (Reviewer 2 check V1066-A02).
- **Service module types** (result, process, resource modules) -> Service, kind of (Reviewer 2 check V1066-R10).
- **Use cases and scenarios** -> Data / knowledge, kind of; the use case REPRESENTS the actions (Reviewer 2 check V1137-R07).
- **Guaranteed lifetime** in a contract -> K05.a05 warranty period (Reviewer 2 check V0868-A10). **Capability** as a category -> K09.a01 functions realised, not K09.a51 level (V0780-A08).
- **Links, not attributes.** A property of the link between two elements (DSM interaction: independent / unidirectional / two-way) goes in the condition of the relation (V0244-A08).
- **Relations.** A contract that covers services: Contract has part Service (COMPOSITION). A party that measures a provider with penalties: CONTRACTUAL, penalties in K21.a12, the indicator EVALUATES the offering (V0860-R19). Contract-net bidding among software agents -> OTHER (V0774-R21). A unit that ensures a function -> Business unit REALISATION Function (V1058-R11). A component realises its behaviour (V0718-R26).
- **One construct per row** (brand / time to market; due time / repair time; contract duration / customer distribution).

## Rules added at the end of Round 7

- **Cost driver (decision #1).** The variables a cost indicator is computed from (activity-based costing drivers, CER drivers) -> K46.a06 cost driver (set), whatever object carries them (process, resource, cost object).
- **Port parameter (decision #2).** Port parameters of interfaces (name, value, min, max, unit) -> waiting code "port parameter" on K17 (V0707 + V0655, independence to confirm).
- **Service level (decision #3).** Ordinal level or depth at which a service is offered with a product -> K11.a27 service level; K11.a22 service quality level stays scalar.
- **Lineages (decision #4).** Danni Chang group (SJTU School of Design): V0699, V0048, V0119 (V0313 probable). Ming group (SJTU Industrial Engineering): V0365, V1200. Chang F., Zhou et al.: V0380 extends V0565. Zhu / Gao: V1032, V1028, V1144. SFB/TR 29 IPS2: V1050, V1152. Li, Ji (Zhejiang): V1056, V0962. Trevisan / Brissaud (G-SCOP): V0973 (pilot), V0984. Shimomura / Service Engineering: V1185 (original of the V1043 model and elevator case) with V1019, V1014, V1043, V1005, V0202, V0817, V0950. One source each.
- **Engineering characteristics (decision #4).** Product- and service-related ECs (QFD, CSP) -> Requirement / goal (K27), kind of, with target K27.a01 and importance weight K27.a04 (as V1144); the options an EC can take are the domain of a variable (Parameters sheet), not an attribute.
- **Problems and pain points (decision #5)** -> Demand (K45), same.
- **Digital twin views (decision #6)** -> Data / knowledge, related, part of the twin, with an OTHER access relation from the stakeholder; access rights go to the interoperability track.
- **Risk (decision #7).** Hazard factors -> Risk (part of); peril event -> Event (same) with occurrence K36.a05 and loss degree K36.a06; consequences -> Event (related); causal links -> TRIGGER.
- **Organisational units (decision #8).** Department, service unit, team -> Business unit (K24) whatever firm owns it; the firm is the VE member firm (K21) it is part of.
- **Directions.** Input / output is the direction of a flow (FLOW relations), not its type (K39.a01 = material / energy / information / money); a flow both ways -> K17.a04 orientation = in-out (Reviewer 2 checks V1032-A08, V0655-A07).
- **Compatibility rules** are restrictions: Requirement / goal CONSTRAINS Interface (V0655-R16). **A network model** represents its nodes (K40 REPRESENTS), not has part (V0380-R02).

## Rules added at the end of Round 6

- **Same authors, same model (decision #1).** Two records with the same authors and the same model (V1108, V1173) stay two included reports but count once wherever sources are counted (NEW codes, C2E support); flag a possible duplicate publication in the PRISMA notes.
- **Research-group lineages (decision #2).** Service Engineering (Shimomura / Sakao: V0817, V1014, V0950 with V1019, V1043, V1005, V0202), Shen et al. (V0864, V1114, V1167), Sheng (V0589, V1095), Rennpferdt / Krause (V0248, V0616), Medini / Boucher (V0651, V0467) = one source each. A shared concept with different authors (V0962 and V0589, "generalized product") is two sources.
- **Description vs situation (decision #3).** The data or model that describes a situation (digital twin virtual entity and data module, context data, user modality) = Data / knowledge (K40) + REPRESENTS; the situation itself (environment, operating conditions, systems outside the provider's control) = Context (K42).
- **Simulation agents (decision #4).** An agent of an agent-based model is coded by the element it represents (system agent -> PSS element; context agent -> Context); a value function aggregating value dimensions = PVM (K53).
- **IPS2 use models (decision #5).** Service initiative -> K36.a02 origin; production responsibility -> K05.a04; who supplies operating or maintenance personnel -> PROVISION with the use model in the condition.
- **Process notations (decision #6).** A process map is Data / knowledge + REPRESENTS the process; notation elements are coded by what they stand for (actor K19, activity / sub-process / by-process K28 with K28.a20, event and milestone K36, weakness K49 related, information feedback K39); graphic symbols and layout rules are not coded.
- **Has-part between Element group and PSS element (decision #7).** Only Element group has part PSS element; the reverse rows become OTHER "is linked to".
- **Who carries out a service** is an Actor that PROVISIONS the service, not an attribute (Reviewer 2 check V0962-A09).
- **Group -> variant = COMPOSITION** with the XOR selection in the condition, not SPECIALISATION (Reviewer 2 check V0864-R09); a case PSS partitioned into modules has part the modules (V0980-R10).
- **A knowledge graph of a case REPRESENTS the case PSS** (Reviewer 2 check V0912-R15).
- **A plural is not a multiplicity** (rule 8 applied again: V0157-R01, R07, V1388-R04).

## Rules added at the end of Round 5

- **Model from the authors' own earlier work (decision #3).** Own model when the paper uses the earlier model as its own and extends, adapts or instantiates it (V0696, V1402, V1098, V1054); adopted when it is restated without change in a background or related-work section (V0616 Section 2).
- **One source per research group (decision #4).** Two reports of the same research group or model lineage count as one source for adding a NEW code (protocol rule 10 widened): uptime (V1114, V1167) and function parameter (V1019) wait.
- **Service Engineering "service" and entities (decisions #1-#2).** The group's "service" (service activities plus physical products) = PSS solution (K02); its entities = PSS element (K08) same, the entity type in K08.a01 element kind, no second parent.
- **DETERMINES.** Reserved for the broker or initiating member firm determining the Demand (decision 15); a firm that defines evaluation criteria or chooses a combination of elements -> OTHER with the verb in the condition (Reviewer 2 checks V0140-R20, V1102-R05).
- **A process that creates an element -> ACTS_ON**, not REALISATION (REALISATION = an element realising a function, a requirement or a service) (Reviewer 2 checks V0208-R26, V1167-R40).
- **One code = one value type.** When a row's value type differs from the code's, recode to a NEW code with the right value type (V1402 age in years, V1047 process state, V1043 satisfaction mapping) or set the code's value type (V1054-A02, A07; carried to V1013-A08, V1054-A05, A11).
- **Restrictions are constraints.** Module restrictions -> Requirement / goal object (kind of: constraint) with K27.a08 that CONSTRAINS the module (V1013).
- **Categories of a money flow.** Investment, energy cost, personnel cost, service fee are a NEW cash-flow category of a Flow whose K39.a01 type = money (V0696).
- **Variety of a component.** Standard / variant / optional -> K13.a01 classification, not K08.a08 module status (Reviewer 2 comment V0616-A02).

## Rules added at the end of Round 4

- **Contracts between member firms (decision 10 revised).** Contracts and terms between firms are coded and counted like any other row, no longer flagged "outside engine scope": a firm or role that holds a contract -> CONTRACTUAL to Contract (read "is party to"); a contract between two actors -> CONTRACTUAL actor -> actor (read "contracts with", the awarding party first); the terms -> K05 attributes (contract type, obligations, terms of payment, warranty period, duration) or K25.a02 / K21.a12. Bidding: the bid -> RESPONDS (to the order or to the published requirements), the award -> ROLE_ASSIGNMENT (role) or CONTRACTUAL (contract), the award criteria in the condition (V1172-R16, R18, R26, R27). C2E item C10 now reads "Contracts between member firms; roles or contracts awarded by bidding (decision 10 revised)".
- **Notation of a paper.** When a paper defines a multiplicity symbol (V1114: "*" after a property = many instances), record it on every row that carries it ("- *"), not only on some (Reviewer 2 check V1114-R05).
- **Resources are not parts.** "hasResource", "uses", "requires resource" -> SUPPORT Resource -> element, read actively, the author wording in the condition (rule 5; Reviewer 2 check V1114-R13).
- **Counts and XOR are not multiplicities.** "n_k instances", "J1 + J2 + J3" or an XOR choice go to the condition, not to the multiplicity (rule 8; Reviewer 2 check V0660-R02, R04).
- **Slots are not attributes.** A placeholder for the attributes of an element ("attribute parameter", Xatt) is not coded (Reviewer 2 check V1019-A06, as V0146 Xatt in Round 3).
- **One description code.** Every described object (element, request, requirement, service content) takes K08.a17 description (text), as K08.a07 id; K36.a08 request description is retired into it.
- **Port direction.** In / out / in-out of a port or a transfer -> K17.a04 orientation (Reviewer 2 checks V0707-A11, V0749-A41).
- **Case PSS.** A case object that holds service modules or groups as well as product parts is the case PSS (K02 case), not the product (Reviewer 2 comment V0660-O15).
- **Two rows from one source.** A NEW code found in two reports that both adopt it from the same source (OWL-S through Shen et al.) counts as one source (new-code review, process type).
- **Constraints, service components, value (decisions #1-#3).** Constraint -> K27 with K27.a08 constraint type; service component -> what it is (Resource or Service); perceived value -> K50 kind of with K50.a03 / a04.

The rules added at the end of Rounds 2 and 3 (codebooks v2.1 and v2.2) and the coding rules of codebook v2 (decisions 1-20) still hold.

## Relation types

COMPOSITION, SPECIALISATION, REALISATION, PROVISION, SUPPORT, PREREQUISITE, EXCLUDES, INTERFACE_COMPATIBILITY, PAIRING_VALUE, FLOW, CONTRACTUAL, EVALUATION, LIFECYCLE, INTERACTION, TRIGGER, CONSTRAINS, CONTEXTUALISATION, ROLE_ASSIGNMENT, EXPRESSES, ACTS_ON, INFLUENCE, PARTICIPATES, BROKERS, DETERMINES, RESPONDS, ISSUES, REPRESENTS, OTHER. REPRESENTS (represents): Data / knowledge -> any element (v2.2). TRIGGER also from an Actor to an Event (initiates). Unchanged in v2.3. v2.9: CONSTRAINS = a limit respected or violated; INFLUENCE = a graded, possibly signed effect; SUPPORT = the target uses the source in order to work; OTHER = fallback; INTERACTION = two-way exchange.

## Classes (38)

Abstract classes: K08 PSS element, K19 Actor. Tags: *new in v2.6* = attribute added at the end of Round 7; papers = pilot + Round 2 + Round 3 + Round 4 + Round 5 + Round 6 + Round 7.

### Offering and solution

#### K01 PSS offering
The commercial offer made to the customer: what is sold and on what terms (business model type, unit of value sold, ownership, price, due date, contract, guaranteed KPIs); one configuration = an offering with one candidate solution (former Scenario). Product-, use- and result-oriented modes are values of K01.a01 PSS type, not objects (Round 9 check V0486).  
Papers: 72 (V0021, V0048, V0055, V0119, V0146, V0155, V0214, V0240, V0248, V0299, V0313, V0347, V0386, V0467, V0479, V0532, V0562, V0565, V0571, V0584, V0615, V0620, V0634, V0651, V0655, V0660, V0687, V0696, V0718, V0749, V0760, V0815, V0817, V0853, V0859, V0860, V0868, V0903, V0907, V0924, V0948, V0963, V0972, V0976, V0978, V0982, V1013, V1038, V1047, V1050, V1067, V1069, V1078, V1095, V1102, V1108, V1114, V1117, V1137, V1145, V1151, V1152, V1167, V1170, V1173, V1178, V1188, V1200, V1317, V1354, V1402, V1406).  
Main relations from it: has part Service (20), has part Product (17), has part Contract (9), has part PSS solution (7), is linked to Actor (3), sends flow to Customer (3), has part Role (3), takes place in Context (3), takes place in Customer segment (3), precedes Lifecycle phase (3), realises Outcome (3), acts on Product (2), realises Demand (2), realises Function (2).  

| id | attribute | value type | papers (pilot + R2 + R3 + R4 + R5 + R6 + R7 + R8 + R9) | note |
|---|---|---|---|---|
| K01.a01 | PSS type (business model) | enum | 25 (3 + 2 + 3 + 2 + 4 + 3 + 3 + 3 + 2) | values: product-oriented, use-oriented, result-oriented, platform-oriented (V0903, decision #1) |
| K01.a02 | unit of value sold | qualitative | 8 (2 + 2 + 0 + 1 + 1 + 0 + 0 + 2 + 0) |  |
| K01.a03 | customizability | enum | 4 (1 + 0 + 0 + 2 + 0 + 1 + 0 + 0 + 0) |  |
| K01.a04 | due date | scalar | 3 (1 + 0 + 0 + 0 + 1 + 0 + 0 + 0 + 1) |  |
| K01.a06 | functions covered | qualitative | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K01.a07 | integration purpose | enum | 2 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 1) |  |
| K01.a08 | ownership holder | enum | 20 (2 + 1 + 3 + 3 + 1 + 3 + 2 + 4 + 1) |  |
| K01.a11 | price | scalar | 12 (1 + 1 + 2 + 1 + 1 + 1 + 1 + 1 + 3) |  |
| K01.a12 | remedies | text | 3 (0 + 1 + 0 + 2 + 0 + 0 + 0 + 0 + 0) | new in v2.1 |
| K01.a13 | value position | enum | 1 (0 + 1 + 0 + 0 + 0 + 0 + 0 + 0 + 0) | new in v2.1 |
| K01.a14 | configuration label | enum | 5 (0 + 1 + 0 + 0 + 0 + 0 + 1 + 3 + 0) | new in v2.1 |
| K01.a15 | payment method | enum | 11 (0 + 0 + 2 + 1 + 1 + 3 + 0 + 3 + 1) | new in v2.2 |

#### K02 PSS solution  (new in iteration 3)
The technical solution the virtual enterprise designs to meet the offering: products, services and infrastructure, how they are integrated, the roles and the delivery processes; several candidate solutions can be generated for one offering. The "service" of the Service Engineering group (Shimomura et al.: service activities plus physical products, the whole PSS) is a PSS solution (Round 5 decision #1).  
Papers: 110 (V0020, V0048, V0055, V0107, V0119, V0128, V0140, V0144, V0146, V0148, V0155, V0157, V0202, V0208, V0214, V0235, V0244, V0248, V0299, V0305, V0313, V0329, V0347, V0348, V0359, V0365, V0380, V0386, V0479, V0486, V0509, V0511, V0532, V0537, V0563, V0565, V0571, V0589, V0608, V0616, V0620, V0634, V0655, V0660, V0691, V0699, V0707, V0749, V0760, V0764, V0766, V0774, V0780, V0815, V0817, V0828, V0846, V0853, V0859, V0864, V0912, V0950, V0962, V0972, V0973, V0976, V0978, V0980, V0981, V0982, V0984, V1005, V1009, V1013, V1014, V1024, V1028, V1032, V1034, V1043, V1050, V1054, V1056, V1058, V1066, V1067, V1068, V1072, V1078, V1095, V1098, V1108, V1114, V1144, V1145, V1151, V1152, V1171, V1172, V1173, V1178, V1185, V1188, V1200, V1302, V1306, V1327, V1388, V1406, V1409).  
Main relations from it: has part PSS element (103), realises Requirement / goal (24), has part Process (11), takes place in Context (9), has part Element group (8), has part Actor (8), precedes Lifecycle phase (8), realises PSS offering (7), has part Resource (6), realises Outcome (6), realises Function (5), has part Interface (5), has part VE member firm (4), has part Delivery network (4).  

| id | attribute | value type | papers (pilot + R2 + R3 + R4 + R5 + R6 + R7 + R8 + R9) | note |
|---|---|---|---|---|
| K02.a01 | integration nature | qualitative | 2 (2 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K02.a02 | tangibility level | enum | 3 (2 + 0 + 0 + 0 + 0 + 1 + 0 + 0 + 0) |  |
| K02.a04 | dominant cost | enum | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K02.a05 | equipment location | text | 2 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 1 + 0) |  |
| K02.a06 | integration intensity | ordinal | 2 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 1) |  |
| K02.a07 | integration point | enum | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K02.a08 | n intangible artefacts | scalar | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K02.a09 | n tangible artefacts | scalar | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K02.a10 | order situation (CTO / ATO / ETO) | enum | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K02.a11 | pairing utility | distribution | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K02.a14 | structural organisation | set | 5 (1 + 0 + 0 + 1 + 0 + 0 + 1 + 2 + 0) |  |
| K02.a15 | technical solution cost | scalar | 3 (1 + 1 + 0 + 0 + 0 + 1 + 0 + 0 + 0) |  |
| K02.a16 | technology role | enum | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K02.a17 | assembly cost | scalar | 1 (0 + 1 + 0 + 0 + 0 + 0 + 0 + 0 + 0) | new in v2.1 |

#### K05 Contract
Agreement fixing obligations, ownership, payment, warranty and risk: between the customer and the virtual enterprise (the offering contract, held through the member firm that leads the order), and between member firms for an order (supply, subcontracting, service or warranty terms between tiers: V1306, V0982, V1172; also V0467, V1406); such a contract may be awarded by bidding (V1172, V1306) (decision 10 revised, 29 Oct 2026; it replaces "no contract between member firms").  
Papers: 27 (V0021, V0214, V0235, V0240, V0467, V0479, V0532, V0634, V0651, V0691, V0815, V0860, V0868, V0948, V0963, V0982, V0984, V1011, V1013, V1050, V1067, V1090, V1098, V1151, V1306, V1317, V1406).  
Main relations from it: has part Service (3), constrains Process (2), realises Demand (2).  

| id | attribute | value type | papers (pilot + R2 + R3 + R4 + R5 + R6 + R7 + R8 + R9) | note |
|---|---|---|---|---|
| K05.a01 | contract duration | scalar | 8 (2 + 1 + 0 + 1 + 0 + 1 + 0 + 3 + 0) |  |
| K05.a02 | contract type | enum | 9 (2 + 2 + 0 + 0 + 2 + 0 + 0 + 2 + 1) |  |
| K05.a03 | obligations | text | 6 (1 + 1 + 1 + 1 + 0 + 1 + 0 + 1 + 0) |  |
| K05.a04 | risk holder | enum | 3 (1 + 0 + 0 + 0 + 0 + 1 + 1 + 0 + 0) | Round 6 decision #5 (IPS2 use models, V1152) |
| K05.a05 | warranty period | scalar | 4 (1 + 0 + 2 + 0 + 0 + 0 + 0 + 1 + 0) | guaranteed / agreed minimum lifetime in a contract (V0868, Round 8) |
| K05.a06 | terms of payment | text | 5 (0 + 1 + 0 + 0 + 2 + 0 + 0 + 1 + 1) | new in v2.1 |
| K05.a07 | cancellation terms | text | 1 (0 + 1 + 0 + 0 + 0 + 0 + 0 + 0 + 0) | new in v2.1 |

#### K07 Offering line
Set of PSS offerings the virtual enterprise proposes for one demand, e.g. one per customer segment; drawn from one platform (the design base of the line).  
Papers: 6 (V0248, V0584, V0687, V0924, V1013, V1117).  
Main relations from it: has part PSS offering (6), has part PSS element (2), has part Platform (2).  

#### K55 Platform  (new in v2.1)
Whole design base of an offering line: everything the virtual enterprise can configure (PSS elements, choice sets and the constraints between them), from which every offering of the line and its candidate solutions are drawn; the elements common to all offerings (V0687 platform) are part of it (Reviewer 2, 28 Oct 2026). Homonyms: an IT platform is Infrastructure (K16); a platform-oriented PSS (intermediary business model) is a value of PSS offering.PSS type (Round 3 decision #1).  
Papers: 12 (V0107, V0208, V0248, V0486, V0584, V0616, V0660, V0687, V0864, V0924, V1013, V1056).  
Main relations from it: has part PSS element (8), has part Element group (4), has part PSS solution (2).  

#### K13 Element group
Set of alternative elements from which a configuration takes one (mandatory) or at most one (optional); a module or component offered in variants is an element group whose variants are PSS elements (Round 2 question 3). A component that can be varied (offered in variants) is an Element group whose variants are elements, linked by COMPOSITION with XOR in the condition; a substitution of one element for another between variants is coded the same way (Round 8 checks V1066, V1317).  
Papers: 27 (V0055, V0107, V0140, V0155, V0305, V0347, V0486, V0532, V0563, V0608, V0615, V0660, V0707, V0853, V0864, V0924, V0948, V0962, V0976, V1013, V1066, V1072, V1095, V1178, V1306, V1317, V1388).  
Main relations from it: has part PSS element (22), realises Requirement / goal (3).  

| id | attribute | value type | papers (pilot + R2 + R3 + R4 + R5 + R6 + R7 + R8 + R9) | note |
|---|---|---|---|---|
| K13.a01 | classification | enum | 14 (1 + 2 + 0 + 1 + 2 + 3 + 1 + 1 + 3) | values: required / mandatory, optional, basic / alternative, common (always included, not chosen: V0660; Round 4 decision #9) |
| K13.a02 | type | text | 3 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 2 + 0) |  |
| K13.a03 | number of alternatives | scalar | 9 (0 + 2 + 0 + 1 + 1 + 0 + 0 + 2 + 3) | new in v2.1 |

#### K08 PSS element  (abstract)
Abstract parent of Product, Service and Infrastructure: what every element of a solution has (price, cost, tangibility, state) and the configuration constraints between elements (requires, excludes). The entities (function carriers) of Service Engineering (hardware, humanware, software) are PSS elements whose type is K08.a01 element kind; no second parent (Round 5 decision #2). An agent of an agent-based model is coded by the element it represents (V0157 system agents; Round 6 decision #4).  
Papers: 49 (V0020, V0048, V0107, V0119, V0140, V0146, V0155, V0157, V0202, V0208, V0248, V0347, V0511, V0532, V0589, V0616, V0634, V0655, V0660, V0687, V0696, V0707, V0760, V0764, V0815, V0828, V0859, V0864, V0903, V0924, V0948, V0950, V0962, V0972, V0973, V0976, V0981, V0982, V1005, V1011, V1019, V1043, V1050, V1054, V1068, V1095, V1137, V1185, V1317).  
Main relations from it: realises Function (39), has part Process (20), supports Process (18), precedes Lifecycle phase (17), sends flow to Data / knowledge (15), realises Requirement / goal (13), has part Data / knowledge (13), has part Interface (11), has part Product (10), sends flow to Actor (7), has part Resource (7), has part Function (5), interacts with Context (5), takes part in Process (5).  

| id | attribute | value type | papers (pilot + R2 + R3 + R4 + R5 + R6 + R7 + R8 + R9) | note |
|---|---|---|---|---|
| K08.a01 | element kind | enum | 26 (2 + 2 + 2 + 2 + 4 + 4 + 4 + 1 + 5) |  |
| K08.a02 | tangibility | enum | 6 (2 + 0 + 1 + 0 + 1 + 1 + 1 + 0 + 0) |  |
| K08.a03 | aptitude | qualitative | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K08.a04 | boundary | set | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K08.a05 | cost | scalar | 20 (1 + 3 + 0 + 1 + 0 + 4 + 2 + 4 + 5) |  |
| K08.a06 | decomposition level | enum | 11 (2 + 0 + 0 + 4 + 1 + 1 + 1 + 2 + 0) |  |
| K08.a07 | id | text | 19 (2 + 3 + 4 + 5 + 1 + 0 + 0 + 2 + 2) | rule 4 extended: every identified object (element, request, order) uses this id code (Reviewer 2 check V1144-A13) |
| K08.a08 | module status | enum | 10 (1 + 0 + 1 + 1 + 2 + 1 + 1 + 1 + 2) |  |
| K08.a09 | price | scalar | 11 (1 + 1 + 2 + 1 + 0 + 0 + 1 + 1 + 4) |  |
| K08.a11 | requirement utility | distribution | 6 (1 + 1 + 0 + 1 + 1 + 0 + 0 + 0 + 2) |  |
| K08.a12 | state | state machine | 11 (3 + 1 + 1 + 0 + 1 + 2 + 0 + 2 + 1) | **v2.9**: state of a product, service or infrastructure element; value type set to state machine; takes the 6 Product rows of the former K09.a04; process and resource states moved to K28.a22 and K33.a08 (uniqueness check #2) |
| K08.a13 | maximum margin | scalar | 1 (0 + 1 + 0 + 0 + 0 + 0 + 0 + 0 + 0) | new in v2.1 |
| K08.a14 | response time | scalar | 10 (0 + 2 + 0 + 2 + 1 + 0 + 4 + 1 + 0) | new in v2.1 |
| K08.a15 | modification cost | scalar | 1 (0 + 1 + 0 + 0 + 0 + 0 + 0 + 0 + 0) | new in v2.1 |
| K08.a16 | interaction effect | enum | 1 (0 + 1 + 0 + 0 + 0 + 0 + 0 + 0 + 0) | new in v2.1 |
| K08.a17 | description | text | 9 (0 + 0 + 2 + 2 + 1 + 1 + 1 + 1 + 1) | **new in v2.3** ; rule as for id (K08.a07): every described object (element, request, requirement, service content) uses this description code (Round 4) |
| K08.a18 | discipline | enum | 3 (0 + 0 + 0 + 1 + 0 + 0 + 0 + 1 + 1) | *new in v2.7*: engineering discipline of an element (mechanical, electrical / electronic, software, service); V0707 (Round 4) + V0859 (Wolfenstetter et al., TUM), independent (Round 8 decision #2) |
| K08.a19 | newness | enum | 2 (0 + 0 + 0 + 0 + 0 + 0 + 0 + 1 + 1) | *new in v2.8*: whether an element is existing, available elsewhere or new (V0972 Yip et al. + V0766 Pezzotta et al., independent; Round 9 decision #1) |

#### K09 Product  (kind of PSS element (K08))
Tangible element of the offering (machine, device, physical good), possibly smart (hardware and software).  
Papers: 128 (V0020, V0021, V0048, V0055, V0119, V0128, V0140, V0144, V0146, V0148, V0155, V0157, V0202, V0208, V0214, V0235, V0240, V0244, V0248, V0299, V0305, V0313, V0329, V0348, V0359, V0365, V0380, V0386, V0467, V0479, V0486, V0509, V0511, V0519, V0532, V0537, V0562, V0563, V0565, V0571, V0584, V0589, V0608, V0615, V0616, V0620, V0634, V0651, V0655, V0660, V0687, V0691, V0696, V0699, V0707, V0718, V0749, V0760, V0764, V0774, V0780, V0815, V0828, V0846, V0853, V0859, V0860, V0864, V0868, V0907, V0912, V0924, V0948, V0962, V0963, V0972, V0973, V0976, V0978, V0980, V0981, V0982, V0984, V1005, V1009, V1013, V1014, V1019, V1024, V1028, V1032, V1034, V1038, V1043, V1050, V1054, V1056, V1058, V1066, V1067, V1069, V1072, V1078, V1095, V1098, V1102, V1108, V1114, V1117, V1144, V1151, V1152, V1167, V1170, V1171, V1172, V1173, V1178, V1188, V1200, V1302, V1306, V1317, V1327, V1354, V1402, V1406, V1409).  
Main relations from it: is a kind of PSS element (17), supports Service (14), influences Service (5), sends flow to Infrastructure (5), sends flow to Process (5), creates value with Service (4), requires Service (4), is linked to Service (3), sends flow to VE member firm (3), sends flow to Business unit (3), interacts with Business unit (3), influences Process (3), triggers Event (3), takes place in Context (3).  

| id | attribute | value type | papers (pilot + R2 + R3 + R4 + R5 + R6 + R7 + R8 + R9) | note |
|---|---|---|---|---|
| K09.a01 | functions realised | qualitative | 5 (3 + 0 + 0 + 0 + 1 + 0 + 0 + 1 + 0) |  |
| K09.a02 | failure / wear-out behaviour | model | 9 (2 + 0 + 2 + 0 + 1 + 0 + 2 + 1 + 1) |  |
| K09.a03 | sensing and connectivity | boolean | 12 (2 + 2 + 1 + 0 + 0 + 0 + 2 + 1 + 4) |  |
| K09.a05 | accessibility | qualitative | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K09.a06 | age | qualitative | 3 (1 + 0 + 1 + 0 + 1 + 0 + 0 + 0 + 0) |  |
| K09.a07 | bom model | model | 7 (1 + 0 + 0 + 1 + 1 + 0 + 1 + 2 + 1) |  |
| K09.a08 | business awareness | qualitative | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K09.a09 | context awareness | qualitative | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K09.a10 | contract association | enum | 2 (1 + 0 + 1 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K09.a11 | cycle time | scalar | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K09.a12 | data sharing | qualitative | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K09.a14 | design lifetime | scalar | 8 (1 + 1 + 0 + 2 + 0 + 0 + 0 + 2 + 2) |  |
| K09.a15 | drawings | text | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K09.a16 | efficiency | scalar | 3 (1 + 0 + 1 + 0 + 1 + 0 + 0 + 0 + 0) |  |
| K09.a17 | energy model | model | 2 (1 + 1 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K09.a18 | inference | qualitative | 2 (1 + 1 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K09.a19 | instance granularity | qualitative | 2 (1 + 0 + 0 + 0 + 1 + 0 + 0 + 0 + 0) |  |
| K09.a20 | interface out | qualitative | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K09.a21 | knowledge accumulation | qualitative | 2 (1 + 1 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K09.a22 | location | location | 9 (1 + 0 + 2 + 2 + 3 + 0 + 0 + 1 + 0) |  |
| K09.a23 | m2m cooperation | qualitative | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K09.a24 | maintenance interval | scalar | 3 (1 + 1 + 0 + 0 + 0 + 0 + 1 + 0 + 0) |  |
| K09.a26 | openness | qualitative | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K09.a27 | personalisation | qualitative | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K09.a28 | physical model | model | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K09.a29 | planning type | text | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K09.a30 | proactivity level | enum | 2 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 1) |  |
| K09.a31 | production mode | enum | 2 (1 + 0 + 0 + 1 + 0 + 0 + 0 + 0 + 0) |  |
| K09.a32 | remote controllability | qualitative | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K09.a33 | semantic self description | qualitative | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K09.a34 | sourcing type | enum | 5 (1 + 1 + 0 + 1 + 1 + 0 + 0 + 1 + 0) | v2.4 values owned / bought as iPSS / owned with attachment iPSSs (decision #6) |
| K09.a35 | storability | qualitative | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K09.a36 | unit production cost | scalar | 3 (1 + 0 + 1 + 0 + 0 + 0 + 0 + 0 + 1) |  |
| K09.a37 | user interaction | qualitative | 2 (1 + 1 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K09.a38 | validity period | scalar | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K09.a39 | warranty remaining | scalar | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K09.a40 | differentiation factors | qualitative | 2 (0 + 1 + 0 + 0 + 0 + 1 + 0 + 0 + 0) | new in v2.1 |
| K09.a41 | MTBF | scalar | 1 (0 + 1 + 0 + 0 + 0 + 0 + 0 + 0 + 0) | new in v2.1 |
| K09.a42 | MTTR | scalar | 1 (0 + 1 + 0 + 0 + 0 + 0 + 0 + 0 + 0) | new in v2.1 |
| K09.a43 | downtime | scalar | 1 (0 + 1 + 0 + 0 + 0 + 0 + 0 + 0 + 0) | new in v2.1 |
| K09.a44 | consumables | set | 1 (0 + 1 + 0 + 0 + 0 + 0 + 0 + 0 + 0) | new in v2.1 |
| K09.a45 | depreciation | scalar | 3 (0 + 1 + 0 + 0 + 0 + 1 + 0 + 0 + 1) | new in v2.1 |
| K09.a46 | expected upgrades | text | 1 (0 + 1 + 0 + 0 + 0 + 0 + 0 + 0 + 0) | new in v2.1 |
| K09.a47 | instructions | text | 1 (0 + 1 + 0 + 0 + 0 + 0 + 0 + 0 + 0) | new in v2.1 |
| K09.a48 | technical parameter | scalar | 21 (0 + 2 + 0 + 1 + 2 + 4 + 2 + 8 + 2) | new in v2.1 |
| K09.a49 | technical feature | enum | 10 (0 + 1 + 0 + 0 + 1 + 1 + 2 + 3 + 2) | new in v2.1 |
| K09.a50 | control and execution | qualitative | 3 (0 + 1 + 0 + 0 + 0 + 2 + 0 + 0 + 0) | new in v2.1 |
| K09.a51 | capability level | ordinal | 2 (0 + 0 + 0 + 0 + 1 + 0 + 1 + 0 + 0) | new in v2.1 ; adopted |
| K09.a52 | reliability | scalar | 2 (0 + 0 + 0 + 1 + 0 + 0 + 0 + 1 + 0) | *new in v2.7*: reliability of the product as a score or probability; MTBF (K09.a41) is one specific measure; V0749 (Round 4) + V0780 (Esheiba et al.), independent (Round 8 decision #2) |
| K09.a53 | size | scalar | 2 (0 + 0 + 1 + 0 + 0 + 0 + 0 + 0 + 1) | *new in v2.8*: physical size of a product (V0903 + V1009 Komoto & Tomiyama, independent; Round 9 decision #1) |

#### K11 Service  (kind of PSS element (K08))
Intangible element of the offering delivered to the customer (maintenance, training, diagnosis, data analysis ...), possibly smart. Result, process and resource modules of a service (V1066) are kinds of service module (Service, kind of), each with its contents (result, process, resources) (Round 8 check).  
Papers: 114 (V0020, V0021, V0048, V0055, V0128, V0144, V0148, V0155, V0202, V0208, V0214, V0235, V0240, V0244, V0248, V0299, V0305, V0313, V0329, V0348, V0359, V0365, V0380, V0386, V0467, V0479, V0486, V0509, V0511, V0519, V0532, V0537, V0562, V0563, V0565, V0571, V0584, V0589, V0608, V0615, V0616, V0620, V0634, V0651, V0655, V0660, V0687, V0691, V0696, V0699, V0707, V0718, V0749, V0760, V0764, V0766, V0774, V0780, V0815, V0828, V0846, V0853, V0864, V0868, V0903, V0907, V0912, V0924, V0948, V0962, V0963, V0972, V0976, V0978, V0980, V0981, V0982, V1009, V1013, V1014, V1019, V1024, V1028, V1032, V1034, V1038, V1047, V1050, V1054, V1056, V1066, V1067, V1069, V1072, V1078, V1095, V1102, V1108, V1114, V1117, V1144, V1152, V1167, V1170, V1171, V1172, V1173, V1178, V1200, V1302, V1306, V1317, V1388, V1406).  
Main relations from it: acts on Product (24), is a kind of PSS element (10), requires Product (9), takes place in Lifecycle phase (7), influences Product (6), supports Product (5), interacts with Product (3), realises Outcome (3), has part Service feature (2), supports Function (2), acts on Customer (2), has part Outcome (2), realises Process (2), responds to Demand (2).  

| id | attribute | value type | papers (pilot + R2 + R3 + R4 + R5 + R6 + R7 + R8 + R9) | note |
|---|---|---|---|---|
| K11.a01 | customisation level | enum | 4 (3 + 0 + 1 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K11.a02 | intangibility | qualitative | 2 (2 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K11.a03 | autonomy | qualitative | 2 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 1) |  |
| K11.a04 | communication | qualitative | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K11.a05 | connectedness | qualitative | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K11.a06 | data based | qualitative | 2 (1 + 1 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K11.a08 | frequency (periodicity) | scalar | 7 (1 + 2 + 0 + 0 + 0 + 2 + 0 + 0 + 2) |  |
| K11.a09 | heterogeneity | qualitative | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K11.a10 | inseparability | boolean | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K11.a11 | intelligence | qualitative | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K11.a12 | offering integration | qualitative | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K11.a13 | perishability | qualitative | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K11.a14 | security | qualitative | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K11.a15 | service type | enum | 29 (1 + 2 + 2 + 1 + 4 + 4 + 5 + 8 + 2) |  |
| K11.a16 | user control | qualitative | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K11.a17 | user value | qualitative | 2 (1 + 1 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K11.a18 | maintenance strategy | enum | 10 (0 + 1 + 0 + 0 + 0 + 1 + 2 + 5 + 1) |  |
| K11.a19 | service scope | qualitative | 4 (0 + 1 + 0 + 1 + 1 + 1 + 0 + 0 + 0) | new in v2.1 |
| K11.a20 | payment periodicity | scalar | 2 (0 + 1 + 0 + 0 + 0 + 0 + 0 + 0 + 1) | new in v2.1 |
| K11.a21 | service value coefficient | scalar | 1 (0 + 1 + 0 + 0 + 0 + 0 + 0 + 0 + 0) | new in v2.1 |
| K11.a22 | service quality level | scalar | 5 (0 + 1 + 0 + 0 + 1 + 0 + 1 + 1 + 1) | new in v2.1; **v2.9**: how well a service is delivered (score, %, stars, SLA qualities); V0329 moved to K11.a27 (uniqueness check #1) |
| K11.a23 | supply form | enum | 3 (0 + 1 + 0 + 1 + 0 + 1 + 0 + 0 + 0) | new in v2.1 |
| K11.a24 | service duration | enum | 1 (0 + 1 + 0 + 0 + 0 + 0 + 0 + 0 + 0) | new in v2.1 |
| K11.a25 | data-driven service archetype | enum | 1 (0 + 1 + 0 + 0 + 0 + 0 + 0 + 0 + 0) | new in v2.1 |
| K11.a26 | capability novelty | boolean | 1 (0 + 1 + 0 + 0 + 0 + 0 + 0 + 0 + 0) | new in v2.1 |
| K11.a27 | service level | ordinal | 6 (0 + 0 + 0 + 0 + 1 + 1 + 1 + 2 + 1) | *new in v2.6*: ordinal level (depth) of a service offered with a product; V0589 + V0055, independent; **v2.9**: + V0329 (service level index m: basic, advanced) |
| K11.a28 | degree of automation | enum | 2 (0 + 0 + 0 + 0 + 0 + 1 + 0 + 0 + 1) | *new in v2.8*: manual / semi-automated / automated service (V1152 Meier et al., waiting on K02, + V1011 Meier, Roy & Seliger; merged on Service, Round 9 decision #4) |

#### K16 Infrastructure  (kind of PSS element (K08))
Shared or pre-existing technical systems the offering relies on: networks, IT systems, platforms, energy systems, enabling technology; an IT / digital platform (collaborative manufacturing, crowdsourcing, digital twin, cloud) is Infrastructure, not Platform (K55) (Round 3 decision #1).  
Papers: 64 (V0020, V0048, V0119, V0128, V0146, V0157, V0214, V0235, V0299, V0305, V0313, V0348, V0359, V0365, V0467, V0486, V0509, V0519, V0537, V0562, V0584, V0620, V0634, V0655, V0660, V0696, V0699, V0749, V0764, V0774, V0828, V0846, V0859, V0868, V0903, V0924, V0948, V0973, V0976, V0981, V0984, V1013, V1014, V1032, V1050, V1054, V1058, V1069, V1078, V1090, V1102, V1114, V1117, V1137, V1144, V1151, V1170, V1171, V1172, V1302, V1306, V1354, V1406, V1409).  
Main relations from it: supports Service (10), supports PSS solution (7), supports Product (4), is a kind of Resource (4), is a kind of PSS element (3), acts on Product (3), acts on Data / knowledge (3), sends flow to Product (2), supports Operator (2), represents PSS solution (2), supports PSS offering (2), supports Flow (2), is linked to Product (2).  

| id | attribute | value type | papers (pilot + R2 + R3 + R4 + R5 + R6 + R7 + R8 + R9) | note |
|---|---|---|---|---|
| K16.a01 | infrastructure type | enum | 9 (1 + 1 + 0 + 1 + 1 + 0 + 0 + 2 + 3) |  |
| K16.a02 | pre existing | boolean | 2 (1 + 1 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K16.a03 | shared or dedicated | boolean | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K16.a04 | databases | set | 7 (0 + 1 + 2 + 1 + 0 + 0 + 2 + 1 + 0) | new in v2.1 |
| K16.a05 | components | set | 13 (0 + 0 + 4 + 1 + 4 + 2 + 2 + 0 + 0) | new in v2.2 |
| K16.a06 | architecture layer | enum | 4 (0 + 0 + 0 + 0 + 0 + 0 + 0 + 1 + 3) | *new in v2.8*: layer of a layered architecture, open value list of layer names (V0774 + V0846, V0128, V1302: four independent groups; Round 9 decision #1) |

#### K14 Service feature
Customer-perceived capability of a service, realised by functions.  
Papers: 5 (V0634, V0828, V1114, V1167, V1171).  
Main relations from it: realises Service (1).  

| id | attribute | value type | papers (pilot + R2 + R3 + R4 + R5 + R6 + R7 + R8 + R9) | note |
|---|---|---|---|---|
| K14.a01 | abstraction level | scalar | 2 (1 + 1 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K14.a02 | customer perceived | boolean | 2 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 1) |  |

#### K15 Function
What an element or the offering does: transformation of inputs into outputs, realised by products and services. FBS behaviour (how the structure achieves a function) is coded Function, related (V0749, V0208).  
Papers: 57 (V0020, V0048, V0128, V0140, V0146, V0202, V0208, V0248, V0313, V0380, V0479, V0486, V0519, V0532, V0562, V0565, V0620, V0655, V0687, V0696, V0707, V0718, V0749, V0760, V0764, V0766, V0780, V0815, V0817, V0828, V0859, V0860, V0868, V0912, V0950, V0978, V0980, V0984, V1005, V1013, V1014, V1019, V1028, V1032, V1043, V1050, V1056, V1058, V1068, V1069, V1072, V1114, V1117, V1144, V1167, V1185, V1188).  
Main relations from it: realises Requirement / goal (21), sends flow to Flow (5), realises Service (2), has part Requirement / goal (2).  

| id | attribute | value type | papers (pilot + R2 + R3 + R4 + R5 + R6 + R7 + R8 + R9) | note |
|---|---|---|---|---|
| K15.a01 | inputs | set | 5 (1 + 0 + 1 + 0 + 1 + 0 + 0 + 2 + 0) |  |
| K15.a02 | outputs | set | 5 (1 + 0 + 1 + 1 + 1 + 0 + 0 + 1 + 0) |  |
| K15.a03 | offering cost | scalar | 1 (0 + 1 + 0 + 0 + 0 + 0 + 0 + 0 + 0) | new in v2.1 |
| K15.a04 | weight (degree of importance) | scalar | 7 (0 + 1 + 0 + 1 + 1 + 2 + 1 + 0 + 1) | new in v2.1 |
| K15.a05 | cost type | enum | 1 (0 + 1 + 0 + 0 + 0 + 0 + 0 + 0 + 0) | new in v2.1 |

#### K17 Interface
Functional, structural or information link between elements, through which they interact; a touchpoint (physical or service system touchpoint) where actors meet the service system is an Interface (Round 3 decision #5).  
Papers: 27 (V0020, V0146, V0202, V0486, V0519, V0571, V0655, V0707, V0764, V0766, V0828, V0846, V0924, V0962, V0973, V0984, V1009, V1013, V1014, V1019, V1054, V1114, V1167, V1171, V1302, V1406, V1409).  
Main relations from it: interfaces with PSS element (3), interfaces with Data / knowledge (2), supports Service (2).  

| id | attribute | value type | papers (pilot + R2 + R3 + R4 + R5 + R6 + R7 + R8 + R9) | note |
|---|---|---|---|---|
| K17.a01 | dimension | enum | 2 (1 + 0 + 0 + 0 + 1 + 0 + 0 + 0 + 0) |  |
| K17.a02 | internal external | enum | 2 (1 + 0 + 0 + 0 + 0 + 0 + 1 + 0 + 0) |  |
| K17.a03 | kind | enum | 13 (1 + 1 + 2 + 1 + 3 + 1 + 2 + 0 + 2) |  |
| K17.a04 | orientation | enum | 8 (1 + 0 + 1 + 2 + 3 + 0 + 1 + 0 + 0) | direction of transfer: one-way / bidirectional, in / out / in-out (ports of V0707, V0749; NEW flow direction mapped, Round 4); flow both ways = in-out (V0655, Round 7) |
| K17.a05 | visibility | enum | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |

#### K18 Service evidence
Physical object that represents an intangible service or its quality to the customer.  
Papers: 2 (V1078, V1114).  
Main relations from it: is linked to Service (2).  

| id | attribute | value type | papers (pilot + R2 + R3 + R4 + R5 + R6 + R7 + R8 + R9) | note |
|---|---|---|---|---|
| K18.a01 | kind | enum | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |

#### K50 Outcome
Result or value-in-use the customer perceives from the offering; the value perceived by the customer or the stakeholders (benefits against sacrifices) is an Outcome (Round 4 decision #3).  
Papers: 24 (V0020, V0128, V0214, V0299, V0359, V0365, V0532, V0562, V0571, V0584, V0620, V0718, V0749, V0948, V0981, V1069, V1078, V1114, V1167, V1170, V1178, V1200, V1306, V1409).  
Main relations from it: evaluates Process (1), evaluates PSS offering (1), takes place in Process (1), has part Requirement / goal (1), realises Actor (1), influences PSS solution (1).  

| id | attribute | value type | papers (pilot + R2 + R3 + R4 + R5 + R6 + R7 + R8 + R9) | note |
|---|---|---|---|---|
| K50.a01 | tangibility | enum | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K50.a02 | perception dimension | list | 7 (0 + 1 + 2 + 1 + 1 + 0 + 1 + 0 + 1) | new in v2.1 |
| K50.a03 | customer sacrifice | set | 2 (0 + 0 + 0 + 1 + 1 + 0 + 0 + 0 + 0) | **new in v2.3** ; also V0749 (adopted from Dong et al. 2011, not counted) |
| K50.a04 | benefits | set | 5 (0 + 0 + 0 + 1 + 0 + 0 + 2 + 1 + 1) | **new in v2.3** |

### Actors and organisation

#### K19 Actor  (abstract)
Abstract parent of the parties involved in or affecting the PSS: Customer, VE member firm, Government / regulator. Who carries out a service is an Actor that PROVISIONS the service, not an attribute of the service (Reviewer 2 check V0962-A09).  
Papers: 42 (V0020, V0048, V0146, V0202, V0235, V0299, V0305, V0313, V0348, V0359, V0365, V0467, V0511, V0519, V0532, V0571, V0696, V0718, V0749, V0766, V0817, V0828, V0859, V0868, V0924, V0950, V0962, V0963, V0972, V1019, V1028, V1058, V1067, V1137, V1145, V1170, V1200, V1302, V1317, V1327, V1388, V1409).  
Main relations from it: takes part in Process (10), plays Role (8), expresses Requirement / goal (8), sends flow to Flow (5), sends flow to PSS element (3), evaluates Service (3), has part Customer (3), has part VE member firm (3), takes part in Lifecycle phase (3), interacts with Interface (2), provides Process (2), has part Resource (2), expresses Outcome (2), takes part in PSS offering (2).  

| id | attribute | value type | papers (pilot + R2 + R3 + R4 + R5 + R6 + R7 + R8 + R9) | note |
|---|---|---|---|---|
| K19.a01 | actor kind | enum | 16 (1 + 1 + 2 + 1 + 1 + 2 + 4 + 3 + 1) |  |

#### K20 Customer  (kind of Actor (K19))
User of the PSS offering who judges it (satisfaction, perceived quality); B2B or B2C. In the 3DCE context it takes part in the virtual enterprise: in its delivery network it hosts and uses the product, triggers and receives the service, brings inputs and data and judges the delivery; in design it states its needs and limits, takes part in the processes and evaluates the configurations. Still the counterparty of the contract.  
Papers: 108 (V0020, V0021, V0048, V0055, V0107, V0119, V0144, V0146, V0148, V0155, V0208, V0214, V0235, V0240, V0244, V0299, V0329, V0347, V0348, V0467, V0479, V0486, V0509, V0511, V0519, V0532, V0537, V0562, V0565, V0571, V0584, V0608, V0615, V0620, V0634, V0651, V0655, V0660, V0691, V0699, V0718, V0749, V0760, V0764, V0766, V0774, V0780, V0815, V0828, V0846, V0853, V0859, V0860, V0903, V0907, V0924, V0948, V0950, V0972, V0976, V0982, V0984, V1005, V1009, V1011, V1013, V1014, V1019, V1032, V1034, V1038, V1043, V1047, V1050, V1054, V1056, V1058, V1066, V1067, V1068, V1069, V1072, V1078, V1090, V1095, V1098, V1102, V1108, V1114, V1117, V1137, V1144, V1145, V1151, V1152, V1167, V1172, V1173, V1178, V1185, V1188, V1302, V1306, V1317, V1354, V1402, V1406, V1409).  
Main relations from it: expresses Requirement / goal (41), takes part in Process (25), acquires / owns Contract (18), expresses Demand (13), interacts with VE member firm (12), is a kind of Actor (9), acquires / owns PSS element (8), acquires / owns PSS offering (7), interacts with PSS element (6), sends flow to VE member firm (6), interacts with PSS solution (5), plays Role (4), determines Element group (3), interacts with Interface (3).  

| id | attribute | value type | papers (pilot + R2 + R3 + R4 + R5 + R6 + R7 + R8 + R9) | note |
|---|---|---|---|---|
| K20.a01 | usage / life pattern | qualitative | 9 (2 + 2 + 1 + 0 + 3 + 0 + 0 + 1 + 0) |  |
| K20.a02 | actor nature | enum | 4 (1 + 0 + 0 + 1 + 1 + 0 + 0 + 0 + 1) |  |
| K20.a03 | credit rating | qualitative | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K20.a04 | customer status | boolean | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K20.a05 | customer type | enum | 9 (1 + 2 + 1 + 1 + 0 + 2 + 1 + 0 + 1) |  |
| K20.a06 | household unit | enum | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K20.a07 | known customer | enum | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K20.a08 | negotiated prices | boolean | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K20.a09 | past incidents | boolean | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K20.a10 | price sensitivity | distribution | 4 (1 + 0 + 0 + 0 + 1 + 0 + 1 + 0 + 1) |  |
| K20.a12 | strategic importance | boolean | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K20.a13 | user condition | qualitative | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K20.a14 | user characteristics | set | 9 (0 + 0 + 3 + 1 + 3 + 0 + 0 + 1 + 1) | new in v2.2 |

#### K21 VE member firm  (kind of Actor (K19))
Firm member of the virtual enterprise; has business units, operators and other resources; takes a role in each configuration, which sets the processes it takes charge of and so where its resources and operators are used; one member firm initiates the VE and determines the demand (the broker when there is one; Round 3 decision #9); the broker may be a firm that does not produce, which takes, pools and releases the orders to the members (V1172, Round 4 decision #4); member firms may contract with each other for an order and may win a role or a contract by bidding (decision 10 revised, 29 Oct 2026).  
Papers: 105 (V0020, V0021, V0048, V0055, V0107, V0119, V0140, V0144, V0146, V0148, V0155, V0202, V0214, V0235, V0240, V0244, V0299, V0305, V0329, V0347, V0348, V0380, V0467, V0479, V0486, V0509, V0511, V0519, V0532, V0537, V0562, V0565, V0571, V0584, V0608, V0615, V0620, V0634, V0651, V0660, V0687, V0699, V0718, V0749, V0760, V0766, V0774, V0780, V0815, V0828, V0846, V0853, V0859, V0860, V0903, V0907, V0924, V0948, V0950, V0963, V0972, V0976, V0981, V0982, V0984, V1005, V1009, V1011, V1014, V1019, V1032, V1034, V1038, V1043, V1050, V1054, V1066, V1067, V1068, V1069, V1072, V1078, V1090, V1095, V1098, V1102, V1108, V1114, V1117, V1137, V1144, V1145, V1151, V1152, V1167, V1172, V1173, V1178, V1185, V1188, V1306, V1317, V1402, V1406, V1409).  
Main relations from it: provides PSS element (45), provides PSS solution (29), takes part in Process (17), acquires / owns Contract (16), provides PSS offering (16), is a kind of Actor (12), plays Role (11), provides Process (8), has part Resource (8), has part Business unit (6), expresses Requirement / goal (6), acquires / owns PSS element (4), sends flow to Customer (4), provides Resource (4).  

| id | attribute | value type | papers (pilot + R2 + R3 + R4 + R5 + R6 + R7 + R8 + R9) | note |
|---|---|---|---|---|
| K21.a01 | availability | boolean | 2 (1 + 0 + 1 + 0 + 0 + 0 + 0 + 0 + 0) | **v2.9**: renamed from capacity, same id: whether the firm or provider can take the load at the expected time (V0760); absorbs the waiting V1406 availability (uniqueness check #3) |
| K21.a02 | independence | boolean | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K21.a03 | order book status | qualitative | 2 (1 + 0 + 0 + 1 + 0 + 0 + 0 + 0 + 0) |  |
| K21.a04 | organisational level | enum | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K21.a05 | processes performed | set | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K21.a06 | resources held | boolean | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K21.a07 | contribution to value creation | qualitative | 2 (0 + 1 + 1 + 0 + 0 + 0 + 0 + 0 + 0) | new in v2.1 |
| K21.a08 | perceived value added | qualitative | 1 (0 + 1 + 0 + 0 + 0 + 0 + 0 + 0 + 0) | new in v2.1 |
| K21.a09 | strategic issues | qualitative | 1 (0 + 1 + 0 + 0 + 0 + 0 + 0 + 0 + 0) | new in v2.1 |
| K21.a10 | providing cost | scalar | 3 (0 + 1 + 1 + 0 + 0 + 0 + 0 + 1 + 0) | new in v2.1 |
| K21.a11 | reliability limitations | text | 1 (0 + 1 + 0 + 0 + 0 + 0 + 0 + 0 + 0) | new in v2.1 |
| K21.a12 | performer obligations and penalties | text | 2 (0 + 1 + 0 + 0 + 0 + 0 + 0 + 1 + 0) | new in v2.1 |
| K21.a13 | location | location | 3 (0 + 0 + 1 + 1 + 0 + 0 + 1 + 0 + 0) | new in v2.2 ; shared code with K09.a22 (Product.location) |
| K21.a14 | competences held | qualitative | 13 (0 + 0 + 2 + 2 + 0 + 2 + 3 + 1 + 3) | new in v2.2; **v2.9**: same definition as K24.a01 (competences held by the firm or one of its business units) |

#### K23 Government / regulator  (kind of Actor (K19); new in iteration 3)
Government, policy actor or standardisation body; issues regulations and standards that constrain the solution.  
Papers: 5 (V0020, V0365, V0828, V0860, V1172).  
Main relations from it: acts on Infrastructure (1), interacts with Infrastructure (1), issues Regulation / standard (C2E).  

#### K24 Business unit  (new in iteration 3)
Department or division of a member firm (e.g. its maintenance department); has operators and other resources; plays a role in the one-firm case. Any organisational unit (department, service unit, team) is a Business unit whatever firm it belongs to; the owning firm is the VE member firm it is part of (Round 7 decision #8, V0984).  
Papers: 28 (V0020, V0128, V0140, V0146, V0148, V0467, V0532, V0616, V0707, V0817, V0828, V0860, V0924, V0973, V0984, V1013, V1014, V1038, V1054, V1058, V1078, V1098, V1102, V1108, V1145, V1152, V1173, V1188).  
Main relations from it: takes part in Process (7), has part Resource (4), realises Function (3), provides Service (3), is a kind of Actor (3), acts on Product (2), has part Product (2), plays Role (2), determines Product (2), provides PSS offering (2).  

| id | attribute | value type | papers (pilot + R2 + R3 + R4 + R5 + R6 + R7 + R8 + R9) | note |
|---|---|---|---|---|
| K24.a01 | competences held | qualitative | 2 (1 + 0 + 0 + 0 + 1 + 0 + 0 + 0 + 0) | **v2.9**: same definition as K21.a14 |
| K24.a02 | division of labour | qualitative | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K24.a03 | state | state machine | 1 (0 + 1 + 0 + 0 + 0 + 0 + 0 + 0 + 0) | new in v2.1 |
| K24.a04 | staff size | scalar | 1 (0 + 1 + 0 + 0 + 0 + 0 + 0 + 0 + 0) | new in v2.1 |
| K24.a05 | dispatching rule | enum | 2 (0 + 0 + 0 + 0 + 0 + 0 + 0 + 1 + 1) | *new in v2.8*: rule by which a unit orders its queue of jobs (FCFS, EDD, SPT, CR, SRPT, ...) (V1038 Kuo + V0148 Jiang group, independent; Round 9 decision #1) |

#### K25 Role
Set of responsibilities a configuration assigns to a member firm (general case) or a business unit (one-firm case): designer, manufacturer, logistics provider, service provider (support, maintenance), reconditioner / recycler. A role may be awarded per order by bidding among member firms: the members bid, the winner takes the role (V1172: the winning member becomes project leader), and the leader awards contracts to the best bids for the work it subcontracts (decision 10 revised, 29 Oct 2026).  
Papers: 24 (V0202, V0299, V0359, V0467, V0479, V0532, V0571, V0749, V0817, V0828, V0846, V0924, V0963, V0982, V0984, V1013, V1054, V1098, V1170, V1172, V1306, V1317, V1327, V1406).  
Main relations from it: provides PSS element (5), provides Process (5), takes part in Process (4), provides PSS offering (2).  

| id | attribute | value type | papers (pilot + R2 + R3 + R4 + R5 + R6 + R7 + R8 + R9) | note |
|---|---|---|---|---|
| K25.a01 | role | enum | 8 (1 + 0 + 1 + 1 + 2 + 0 + 2 + 1 + 0) |  |
| K25.a02 | role fees and payment terms | text | 1 (0 + 1 + 0 + 0 + 0 + 0 + 0 + 0 + 0) | new in v2.1 |

#### K51 Virtual enterprise  (new in iteration 3)
One or more firms that respond jointly to a market demand by designing a smart PSS (general case); in the 3DCE context it designs the solution, the processes and its delivery network together, with the customer involved; a single-firm PSS is its one-member case.  
Papers: 15 (V0305, V0479, V0532, V0651, V0817, V0903, V0924, V1054, V1090, V1108, V1152, V1170, V1172, V1173, V1306).  
Main relations from it: provides PSS offering (16), has part VE member firm (13), has part Delivery network (2), has part Business unit (2), has part Actor (2).  

| id | attribute | value type | papers (pilot + R2 + R3 + R4 + R5 + R6 + R7 + R8 + R9) | note |
|---|---|---|---|---|
| K51.a01 | collaboration type (SoS type) | enum | 2 (1 + 0 + 0 + 0 + 0 + 0 + 1 + 0 + 0) |  |

#### K26 Delivery network
Supply chain and service network of the virtual enterprise (the supply-chain dimension of 3DCE, designed together with the solution and the processes): its customers, operators, product units, resources and flows, arranged in each configuration by the roles.  
Papers: 23 (V0021, V0146, V0214, V0313, V0467, V0479, V0486, V0509, V0651, V0699, V0749, V0976, V0981, V0982, V1011, V1013, V1024, V1078, V1172, V1188, V1306, V1317, V1327).  
Main relations from it: has part VE member firm (9), has part PSS element (4), has part Actor (4), has part Flow (4), has part Resource (3), has part Customer (2), has part Role (2).  

| id | attribute | value type | papers (pilot + R2 + R3 + R4 + R5 + R6 + R7 + R8 + R9) | note |
|---|---|---|---|---|
| K26.a01 | behaviour model | model | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K26.a02 | network model | model | 3 (1 + 0 + 2 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K26.a03 | resource model | model | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K26.a04 | resource ratio | scalar | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K26.a05 | readiness | qualitative | 1 (0 + 1 + 0 + 0 + 0 + 0 + 0 + 0 + 0) | new in v2.1 |

### Processes and resources

#### K28 Process
Activity of the offering lifecycle inside the VE: design, production, delivery, maintenance, end of life; processes contain processes down to elementary activities; it also covers the processes of the customer that the offering supports (customer activities, user journey), with kind (internal / external) = external, and the integration activities between firm and customer (kind of activity in activity type) (Round 3 decisions #4, #5).  
Papers: 103 (V0021, V0107, V0119, V0140, V0146, V0148, V0157, V0208, V0214, V0235, V0240, V0248, V0299, V0313, V0329, V0380, V0467, V0479, V0486, V0509, V0511, V0532, V0562, V0565, V0571, V0584, V0589, V0608, V0615, V0620, V0634, V0651, V0687, V0691, V0696, V0699, V0707, V0718, V0749, V0760, V0766, V0774, V0780, V0846, V0853, V0859, V0860, V0864, V0868, V0903, V0907, V0912, V0924, V0948, V0962, V0963, V0973, V0976, V0980, V0982, V0984, V1005, V1009, V1013, V1014, V1019, V1028, V1032, V1034, V1038, V1043, V1047, V1050, V1054, V1056, V1058, V1067, V1068, V1069, V1072, V1078, V1090, V1098, V1108, V1114, V1137, V1144, V1145, V1151, V1152, V1167, V1170, V1171, V1178, V1185, V1188, V1200, V1317, V1327, V1388, V1402, V1406, V1409).  
Main relations from it: acts on PSS element (29), realises Function (15), realises Service (10), precedes Lifecycle phase (8), realises PSS solution (7), sends flow to Flow (7), acts on PSS solution (6), acts on Data / knowledge (6), takes place in Lifecycle phase (5), supports PSS element (4), sends flow to Data / knowledge (4), acts on PSS offering (3), supports PSS solution (3), interacts with PSS element (3).  

| id | attribute | value type | papers (pilot + R2 + R3 + R4 + R5 + R6 + R7 + R8 + R9) | note |
|---|---|---|---|---|
| K28.a01 | activities | qualitative | 19 (2 + 1 + 5 + 3 + 3 + 3 + 0 + 2 + 0) |  |
| K28.a02 | activity type | enum | 12 (2 + 0 + 2 + 2 + 1 + 2 + 1 + 1 + 1) | **v2.9**: what the activity does; V0766-A07 moved to K28.a05; V0718-A07 split (non-customer values here) |
| K28.a03 | customer participation | enum | 4 (2 + 1 + 0 + 0 + 0 + 0 + 0 + 0 + 1) |  |
| K28.a04 | resources required | qualitative | 8 (2 + 0 + 1 + 1 + 2 + 1 + 0 + 1 + 0) |  |
| K28.a05 | blueprint area | enum | 16 (1 + 0 + 0 + 2 + 2 + 2 + 2 + 5 + 2) | **v2.9**: renamed from activity area type: position of the activity relative to the customer (customer, onstage / front office, backstage / back office, support); + V0766-A07; V0718-A07 split (customer here) |
| K28.a06 | cost | scalar | 11 (1 + 1 + 3 + 1 + 0 + 1 + 0 + 2 + 2) | **v2.9**: recheck V1327-A?2 (categorical {NC, CC, MC} on a scalar code) at the final consolidation |
| K28.a07 | duration (lead time) | scalar | 16 (1 + 1 + 2 + 1 + 1 + 1 + 2 + 4 + 3) |  |
| K28.a08 | kind (internal / external) | enum | 4 (1 + 0 + 0 + 0 + 2 + 0 + 0 + 1 + 0) |  |
| K28.a10 | queue delay | scalar | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K28.a11 | recorded repair | boolean | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K28.a12 | remote fix probability | scalar | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K28.a13 | second visit rate | scalar | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K28.a14 | spatial properties | qualitative | 2 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 1 + 0) |  |
| K28.a15 | temporal properties | qualitative | 4 (1 + 0 + 0 + 0 + 0 + 2 + 0 + 1 + 0) |  |
| K28.a16 | variants | set | 4 (1 + 0 + 0 + 0 + 2 + 0 + 0 + 1 + 0) |  |
| K28.a17 | technological value added | qualitative | 1 (0 + 1 + 0 + 0 + 0 + 0 + 0 + 0 + 0) | new in v2.1 |
| K28.a18 | exclusions | set | 1 (0 + 1 + 0 + 0 + 0 + 0 + 0 + 0 + 0) | new in v2.1 |
| K28.a19 | trigger condition | text | 5 (0 + 1 + 1 + 0 + 0 + 0 + 1 + 0 + 2) | new in v2.1 |
| K28.a20 | process level | enum | 3 (0 + 0 + 0 + 0 + 1 + 1 + 0 + 1 + 0) | *new in v2.4*: decomposition level of a process (life cycle phase / process / activity; atomic / simple / composite), defined like K08.a06; V0696 + OWL-S rows of V1114, V0749 (adopted) |
| K28.a22 | state | state machine | 3 (0 + 0 + 0 + 0 + 1 + 0 + 0 + 0 + 2) | **new in v2.9**: state of a process / activity (not ready, ready, in progress, finished, error; off / on); V1047 (waiting process state) + V0486 + V0691 rows moved from K08.a12 (uniqueness check #2) |
| K28.a21 | routing pattern | enum | 6 (0 + 0 + 0 + 0 + 1 + 0 + 0 + 1 + 4) | *new in v2.7*: control-flow pattern between activities (sequence, parallel / concurrent, choice / selective, synchronisation); V1167 (Round 5) + V1069 (Zhu, Jiang, Huang & Qu), independent (Round 8 decision #2) |

#### K38 Lifecycle phase
Phase of the offering lifecycle, from design to disposal: design, production, delivery, use (with maintenance), end of life (reconditioning, remanufacturing, recycling, disposal).  
Papers: 51 (V0107, V0128, V0146, V0148, V0202, V0208, V0235, V0240, V0244, V0248, V0299, V0348, V0467, V0479, V0532, V0571, V0589, V0615, V0616, V0620, V0696, V0718, V0749, V0760, V0846, V0864, V0948, V0962, V0976, V0981, V0982, V1011, V1013, V1032, V1047, V1050, V1056, V1066, V1072, V1078, V1102, V1144, V1151, V1152, V1170, V1172, V1188, V1306, V1354, V1402, V1406).  
Main relations from it: has part Process (3).  

| id | attribute | value type | papers (pilot + R2 + R3 + R4 + R5 + R6 + R7 + R8 + R9) | note |
|---|---|---|---|---|
| K38.a01 | phase | enum | 23 (1 + 0 + 4 + 4 + 8 + 3 + 2 + 0 + 1) |  |

#### K36 Event
Occurrence that triggers or results from processes: failure, service request, external event, sensor alarm.  
Papers: 29 (V0021, V0240, V0380, V0486, V0565, V0615, V0634, V0691, V0774, V0860, V0868, V0973, V0981, V0984, V1024, V1038, V1047, V1067, V1069, V1072, V1078, V1108, V1144, V1145, V1151, V1170, V1185, V1200, V1406).  
Main relations from it: triggers Process (18), triggers Service (5), acts on Product (4), is linked to Product (2).  

| id | attribute | value type | papers (pilot + R2 + R3 + R4 + R5 + R6 + R7 + R8 + R9) | note |
|---|---|---|---|---|
| K36.a01 | request type | enum | 4 (2 + 0 + 1 + 1 + 0 + 0 + 0 + 0 + 0) |  |
| K36.a02 | origin | enum | 5 (1 + 0 + 0 + 0 + 0 + 2 + 2 + 0 + 0) | Round 6 decision #5 (IPS2 use models, V1152) |
| K36.a03 | time | scalar | 5 (1 + 0 + 1 + 0 + 1 + 0 + 0 + 0 + 2) |  |
| K36.a04 | failure cause | text | 1 (0 + 1 + 0 + 0 + 0 + 0 + 0 + 0 + 0) | new in v2.1 |
| K36.a05 | occurrence | ordinal | 3 (0 + 1 + 0 + 0 + 0 + 0 + 1 + 1 + 0) | new in v2.1 |
| K36.a06 | severity | ordinal | 3 (0 + 1 + 1 + 0 + 0 + 0 + 1 + 0 + 0) | new in v2.1 |
| K36.a07 | detectability | ordinal | 1 (0 + 1 + 0 + 0 + 0 + 0 + 0 + 0 + 0) | new in v2.1 |

#### K33 Resource
Means a process uses, provided by a member firm (or one of its business units) or by the customer: material (spare parts, tools, materials, machinery), information, or people (Operators, the human kind); with capacity, an owner and capabilities. The role the firm plays in a configuration sets the processes it takes charge of, and so where its resources are used (decision 20); a "service component" made of people, tools or information is a Resource: the construct, not the label, decides (Round 4 decision #2).  
Papers: 47 (V0021, V0148, V0244, V0248, V0299, V0347, V0365, V0467, V0532, V0562, V0584, V0615, V0620, V0691, V0707, V0718, V0749, V0760, V0766, V0780, V0817, V0859, V0860, V0864, V0903, V0907, V0963, V0980, V0981, V0984, V1019, V1024, V1028, V1032, V1047, V1050, V1054, V1069, V1078, V1114, V1144, V1151, V1152, V1167, V1172, V1200, V1306).  
Main relations from it: supports Process (19), supports Service (5), realises Function (3), is linked to Interface (3), takes part in Process (3), is a kind of PSS element (2).  

| id | attribute | value type | papers (pilot + R2 + R3 + R4 + R5 + R6 + R7 + R8 + R9) | note |
|---|---|---|---|---|
| K33.a01 | kind | enum | 20 (1 + 0 + 2 + 6 + 2 + 3 + 3 + 3 + 0) |  |
| K33.a03 | quality | qualitative | 2 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 1) |  |
| K33.a04 | skills / capabilities | qualitative | 12 (2 + 1 + 1 + 1 + 0 + 1 + 3 + 2 + 1) |  |
| K33.a05 | stochastic behaviour | distribution | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K33.a06 | consumable cost structure | set | 1 (0 + 1 + 0 + 0 + 0 + 0 + 0 + 0 + 0) | new in v2.1 |
| K33.a07 | capacity | scalar | 6 (0 + 1 + 0 + 1 + 1 + 2 + 0 + 0 + 1) | new in v2.1 |
| K33.a08 | state | state machine | 2 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 1) | **new in v2.9**: state of a resource (idle, busy), inherited by Operator; former K34.a04 (V0021) + V0691-A12 moved from K08.a12 (uniqueness check #2) |

#### K34 Operator  (kind of Resource (K33); new in iteration 3)
Human resource (a kind of Resource, decision 20): a person who performs activities (maintenance, production or other service agent), belonging to a member firm (in one of its business units) or, when the customer takes part in a process, provided by the customer; has its own cost and location and inherits the resource state (K33.a08).  
Papers: 40 (V0021, V0140, V0208, V0214, V0299, V0329, V0347, V0380, V0386, V0467, V0509, V0532, V0584, V0651, V0655, V0687, V0691, V0707, V0749, V0774, V0828, V0907, V0924, V0963, V0973, V0984, V1005, V1019, V1028, V1038, V1043, V1069, V1072, V1098, V1114, V1144, V1151, V1152, V1188, V1354).  
Main relations from it: takes part in Process (9), is a kind of Resource (8), acts on Data / knowledge (5), is a kind of Actor (3), interacts with Customer (2), interacts with Product (2).  

| id | attribute | value type | papers (pilot + R2 + R3 + R4 + R5 + R6 + R7 + R8 + R9) | note |
|---|---|---|---|---|
| K34.a01 | hourly cost | scalar | 4 (1 + 0 + 0 + 0 + 0 + 1 + 0 + 1 + 1) |  |
| K34.a02 | location | distribution | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K34.a05 | kind of activity | enum | 1 (C2E + 1 in R8 + 0) |  |

#### K39 Flow
Transfer between parts of the PSS or between stakeholders: energy, material, information, money, and the products and services exchanged as value objects (V0467, Round 2 question 1).  
Papers: 36 (V0140, V0235, V0313, V0365, V0467, V0479, V0562, V0565, V0620, V0655, V0696, V0699, V0718, V0766, V0774, V0817, V0859, V0860, V0868, V0973, V0980, V0981, V1005, V1009, V1014, V1019, V1028, V1032, V1034, V1038, V1067, V1069, V1144, V1145, V1317, V1409).  
Main relations from it: sends flow to Process (4), sends flow to Function (3).  

| id | attribute | value type | papers (pilot + R2 + R3 + R4 + R5 + R6 + R7 + R8 + R9) | note |
|---|---|---|---|---|
| K39.a01 | type | enum | 20 (1 + 1 + 1 + 2 + 2 + 2 + 4 + 7 + 0) |  |

#### K40 Data / knowledge
Data, information or knowledge produced, exchanged or stored: usage, state and repair data from the IoT elements, business information. The data or model that describes a situation (digital twin virtual entity, DT data, context data, user modality) is Data / knowledge with REPRESENTS (Round 6 decision #3, V0764, V0119). A view of a digital twin (the part of it a given stakeholder may read or command) is Data / knowledge, related, part of the twin; access rights are taken up in the interoperability track (Round 7 decision #6, V0359). Use cases and scenarios are descriptions of events (Data / knowledge, kind of) that REPRESENT the actions (Process) (Round 8 check V1137). Meta-model constructs of PSS definition schemes (reified relationships of V1317 and V0859) are not classes: their kinds are coded as relation types (Round 8 decision #1). A layered framework or architecture of a PSS is a description (Data / knowledge, kind of) that REPRESENTS the PSS; its layers take K16.a06 architecture layer (Round 9 check V0846).  
Papers: 104 (V0020, V0021, V0048, V0107, V0119, V0128, V0140, V0144, V0146, V0148, V0157, V0202, V0208, V0214, V0235, V0240, V0244, V0248, V0299, V0313, V0347, V0348, V0359, V0365, V0380, V0386, V0479, V0486, V0509, V0519, V0532, V0537, V0562, V0563, V0571, V0584, V0589, V0608, V0615, V0616, V0620, V0634, V0655, V0691, V0696, V0699, V0707, V0718, V0749, V0764, V0766, V0774, V0780, V0815, V0846, V0853, V0859, V0860, V0868, V0907, V0912, V0924, V0948, V0950, V0962, V0976, V0978, V0981, V0984, V1005, V1009, V1011, V1013, V1028, V1032, V1034, V1038, V1047, V1050, V1054, V1058, V1066, V1068, V1069, V1078, V1090, V1095, V1098, V1137, V1144, V1145, V1151, V1152, V1167, V1171, V1172, V1178, V1185, V1188, V1200, V1302, V1306, V1317, V1406).  
Main relations from it: represents PSS solution (28), represents Product (22), represents PSS element (17), represents Process (17), supports Process (12), represents PSS offering (12), supports Service (9), represents Actor (7), represents Function (5), supports Infrastructure (5), supports Requirement / goal (4), sends flow to Product (3), represents VE member firm (3), is linked to PSS element (3).  

| id | attribute | value type | papers (pilot + R2 + R3 + R4 + R5 + R6 + R7 + R8 + R9) | note |
|---|---|---|---|---|
| K40.a01 | content | set | 26 (1 + 3 + 3 + 2 + 5 + 4 + 6 + 0 + 2) |  |
| K40.a02 | prediction accuracy | scalar | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K40.a03 | repair data stock | scalar | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K40.a04 | source | enum | 7 (1 + 1 + 1 + 0 + 1 + 0 + 1 + 0 + 2) |  |
| K40.a05 | analytics stage | ordinal | 2 (0 + 1 + 0 + 0 + 0 + 0 + 0 + 1 + 0) | new in v2.1 |
| K40.a06 | analytics level | ordinal | 1 (0 + 1 + 0 + 0 + 0 + 0 + 0 + 0 + 0) | new in v2.1 |
| K40.a07 | fidelity | ordinal | 2 (0 + 0 + 1 + 0 + 0 + 1 + 0 + 0 + 0) | *new in v2.5*: level of representation detail of a model (low / medium / high; from identifier only to perfect copy); V1406 + V0157, independent |
| K40.a08 | data format | text | 6 (0 + 0 + 0 + 0 + 1 + 0 + 0 + 1 + 4) | *new in v2.7*: type and format of data or analysis results; sits on Data / knowledge, rows on Flow or Actor take this code; V0696 (Round 5) + V0562 (Halstenberg et al.), independent (Round 8 decision #4) |

#### K49 Risk
Risk of not delivering what was sold (quality, price, due date), attached to activities or offers. A weakness marked in a process map (V1145) is coded Risk, related (Round 6 decision #6). A risk is decomposed into its causes (hazard factors: Risk, part of) and its events (peril event, consequences: Event), linked by TRIGGER (Round 7 decision #7, V1200).  
Papers: 8 (V0140, V0467, V0479, V0749, V0760, V0981, V1145, V1200).  
Main relations from it: evaluates Performance indicator (1), is a kind of Requirement / goal (1).  

| id | attribute | value type | papers (pilot + R2 + R3 + R4 + R5 + R6 + R7 + R8 + R9) | note |
|---|---|---|---|---|
| K49.a01 | delivery risk | qualitative | 2 (1 + 1 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |

### Context, demand and evaluation

#### K42 Context
Situation of the PSS: market context of the offering (competitors, kind of market) or operational context of the solution (country, user, situation, environment). The situation itself (environment, operating conditions, systems outside the provider's control) is Context; its description is Data / knowledge (Round 6 decision #3).  
Papers: 43 (V0020, V0140, V0144, V0157, V0208, V0299, V0313, V0359, V0365, V0467, V0537, V0571, V0615, V0620, V0634, V0655, V0699, V0749, V0760, V0764, V0780, V0828, V0868, V0912, V0924, V0972, V0973, V0976, V0981, V0984, V1009, V1011, V1050, V1066, V1067, V1068, V1098, V1137, V1171, V1188, V1200, V1354, V1402).  
Main relations from it: has part Customer (4), influences Requirement / goal (4), has part Interface (3), has part Actor (3), constrains Product (2), has part VE member firm (2), influences Function (2), influences PSS offering (2), constrains PSS offering (2).  

| id | attribute | value type | papers (pilot + R2 + R3 + R4 + R5 + R6 + R7 + R8 + R9) | note |
|---|---|---|---|---|
| K42.a01 | conditions | set | 10 (1 + 2 + 0 + 0 + 2 + 1 + 0 + 3 + 1) |  |
| K42.a02 | kind | enum | 7 (1 + 0 + 0 + 0 + 1 + 1 + 1 + 2 + 1) |  |
| K42.a03 | market state | qualitative | 4 (1 + 2 + 0 + 1 + 0 + 0 + 0 + 0 + 0) |  |
| K42.a04 | business sector | enum | 3 (0 + 1 + 0 + 0 + 0 + 0 + 0 + 2 + 0) | new in v2.1 |

#### K52 Regulation / standard  (new in iteration 3)
Law, policy or norm (e.g. ISO 15118), part of the operational context, issued by a government or standardisation body, constraining the solution.  
Papers: 7 (V0634, V0749, V0828, V0860, V1098, V1151, V1188).  
Main relations from it: constrains PSS solution (3).  

#### K45 Demand
Market demand the virtual enterprise responds to, determined beforehand by the initiating member firm (the broker when there is one; input of the engine): its requirements, its size and its customer segments (decision 15 reworded, Round 3 decision #9). DETERMINES Demand is reserved for the broker or initiating member firm (decision 15); a firm defining evaluation criteria or a combination of elements is OTHER (Round 5 Reviewer 2 checks). A customer problem or pain point (customer problems, stakeholder problems, user pain points) is expressed as Demand (Round 7 decision #5: V0055, V0359, V0699).  
Papers: 25 (V0055, V0144, V0146, V0148, V0208, V0313, V0359, V0467, V0486, V0532, V0651, V0699, V0774, V0780, V0868, V0963, V0976, V1050, V1054, V1067, V1069, V1102, V1172, V1306, V1354).  
Main relations from it: has part Requirement / goal (4), triggers Process (2), has part Customer segment (2), has part Service (2).  

| id | attribute | value type | papers (pilot + R2 + R3 + R4 + R5 + R6 + R7 + R8 + R9) | note |
|---|---|---|---|---|
| K45.a01 | profile | qualitative | 2 (1 + 1 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K45.a02 | size | scalar | 10 (0 + 1 + 2 + 1 + 1 + 2 + 0 + 2 + 1) |  |

#### K54 Customer segment  (new in v2.1)
Group of customers of a demand with similar needs (customer class, persona): its business, profile and expected contribution to turnover and margin; the demand is quantified per segment and each segment can get its own offering of the line (Round 2 question 4).  
Papers: 15 (V0048, V0467, V0479, V0532, V0571, V0615, V0687, V0699, V0766, V0978, V1014, V1019, V1043, V1066, V1185).  
Main relations from it: is linked to Customer (5), has part Customer (3), expresses Requirement / goal (2).  

| id | attribute | value type | papers (pilot + R2 + R3 + R4 + R5 + R6 + R7 + R8 + R9) | note |
|---|---|---|---|---|
| K54.a01 | contribution to turnover and margin | scalar | 1 (0 + 1 + 0 + 0 + 0 + 0 + 0 + 0 + 0) | new in v2.1 |
| K54.a02 | commercial profile | qualitative | 6 (0 + 1 + 1 + 0 + 0 + 0 + 1 + 1 + 2) | new in v2.1 |

#### K27 Requirement / goal
Need or limit of the customers: with a threshold it is a constraint the configuration must meet (e.g. price not over a limit), with a weight a preference used to evaluate configurations. A constraint (limitation on the values allowed on solution properties, for a correct configuration) is a Requirement / goal with a constraint type (element, configuration, resource, port); rules between two elements stay relations on PSS element (requires, excludes) (Round 4 decision #1). Engineering characteristics (product- and service-related ECs of QFD / CSP models) are Requirement / goal, kind of, with their target value (K27.a01) and importance weight (K27.a04) (Round 7 decision #4: V1144, V1028, V0386).  
Papers: 95 (V0020, V0055, V0107, V0140, V0144, V0146, V0148, V0155, V0202, V0208, V0244, V0248, V0299, V0305, V0313, V0329, V0347, V0348, V0359, V0386, V0479, V0486, V0509, V0511, V0532, V0562, V0563, V0565, V0571, V0584, V0589, V0608, V0615, V0616, V0620, V0634, V0655, V0660, V0687, V0696, V0699, V0707, V0718, V0749, V0760, V0766, V0780, V0815, V0817, V0828, V0846, V0853, V0859, V0864, V0907, V0912, V0950, V0962, V0972, V0976, V0984, V1005, V1009, V1011, V1013, V1014, V1019, V1028, V1032, V1034, V1043, V1050, V1054, V1056, V1058, V1066, V1067, V1068, V1072, V1090, V1095, V1102, V1114, V1137, V1144, V1167, V1170, V1172, V1178, V1185, V1188, V1306, V1327, V1388, V1409).  
Main relations from it: constrains PSS element (15), constrains PSS solution (10), constrains Process (8), constrains PSS offering (6), constrains Function (5), precedes Lifecycle phase (5), constrains Element group (3), influences PSS element (3), constrains Interface (2), sends flow to Process (2), is linked to Product (2), is a kind of Data / knowledge (2).  

| id | attribute | value type | papers (pilot + R2 + R3 + R4 + R5 + R6 + R7 + R8 + R9) | note |
|---|---|---|---|---|
| K27.a01 | target / threshold | expression | 22 (2 + 5 + 2 + 1 + 2 + 0 + 2 + 5 + 3) |  |
| K27.a02 | goal type | enum | 24 (1 + 2 + 2 + 2 + 3 + 1 + 5 + 5 + 3) |  |
| K27.a03 | target element | enum | 11 (1 + 1 + 1 + 0 + 2 + 1 + 0 + 3 + 2) |  |
| K27.a04 | weight | scalar | 19 (1 + 3 + 1 + 2 + 1 + 2 + 2 + 3 + 4) |  |
| K27.a05 | need options | enum | 2 (0 + 1 + 0 + 1 + 0 + 0 + 0 + 0 + 0) | new in v2.1 |
| K27.a06 | perception scale | ordinal | 3 (0 + 1 + 0 + 0 + 1 + 1 + 0 + 0 + 0) | new in v2.1 |
| K27.a07 | allowance | expression | 2 (0 + 1 + 0 + 0 + 0 + 0 + 0 + 1 + 0) | new in v2.1 |
| K27.a08 | constraint type | enum | 9 (0 + 0 + 0 + 1 + 2 + 2 + 1 + 3 + 0) | **new in v2.3** ; also V0749 (adopted from Shen et al. 2012; Wang et al. 2014, not counted) |
| K27.a09 | requirement level | enum | 8 (0 + 0 + 1 + 1 + 2 + 0 + 1 + 2 + 1) | **new in v2.3** |
| K27.a10 | Kano category | enum | 1 (0 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 1) | *new in v2.8*: Kano class of a need or quality (basic / must-be, performance, excitement / attractive, indifferent, reverse); features inherit it from the requirement they meet (V0924 + V0815, independent; Round 9 decision #2) |

#### K46 Performance indicator
Measure used to evaluate configurations, from one viewpoint (customer, VE, member firm, environment and society) and one dimension (economic / financial, environmental, social, operational / functional, relational), with a weight.  
Papers: 27 (V0048, V0107, V0140, V0240, V0244, V0299, V0305, V0386, V0467, V0479, V0532, V0620, V0707, V0749, V0760, V0774, V0780, V0963, V0972, V0976, V0978, V0981, V0982, V1067, V1090, V1317, V1409).  
Main relations from it: evaluates PSS offering (7), evaluates PSS solution (6), evaluates Role (3), evaluates Process (3), evaluates Delivery network (2), evaluates Contract (2).  

| id | attribute | value type | papers (pilot + R2 + R3 + R4 + R5 + R6 + R7 + R8 + R9) | note |
|---|---|---|---|---|
| K46.a01 | kind | enum | 2 (2 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K46.a02 | aggregation level | qualitative | 1 (1 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) |  |
| K46.a03 | dimension | enum | 9 (1 + 1 + 0 + 0 + 0 + 0 + 0 + 5 + 2) |  |
| K46.a04 | viewpoint | enum | 6 (0 + 2 + 0 + 0 + 0 + 0 + 1 + 2 + 1) |  |
| K46.a05 | weight | scalar | 4 (C2E + 3 in R8 + 0) |  |
| K46.a06 | cost driver | set | 3 (0 + 0 + 0 + 0 + 0 + 1 + 1 + 0 + 1) | *new in v2.6*: variables a cost indicator is computed from; V0864 + V0240, independent |

#### K53 PVM (process value model)  (new in iteration 3)
Process value model: the evaluation model of a configuration, the same for all configurations: which indicators, viewpoints and weights, computed from the processes of the lifecycle.  
Papers: 6 (V0140, V0157, V0240, V0699, V0963, V1327).  
Main relations from it: has part Performance indicator (3), evaluates Process (2).  

| id | attribute | value type | papers (pilot + R2 + R3 + R4 + R5 + R6 + R7 + R8 + R9) | note |
|---|---|---|---|---|
| K53.a01 | indicator definition | expression | 5 (0 + 1 + 0 + 0 + 1 + 1 + 2 + 0 + 0) | new in v2.1 |

## Uniqueness check and how v2.9 applies it (12 Nov 2026)

Reviewer 2's answers to the five uniqueness checks, checked by Reviewer 1 against the coded rows:

1. **Same-class pairs.** Applied. Keep K11.a22 and K11.a27, V0329-A01 recoded to K11.a27 (ordinal). Reviewer 1 note: V0589 was already coded service level (NEW:service level, one of the two sources of K11.a27), so it does not move. Keep K28.a02 and K28.a05 (renamed blueprint area); V0766-A07 recoded to K28.a05; V0718-A07 split (customer -> K28.a05, product production / product use / functional / non-functional service -> K28.a02). K01.a10 and K08.a10 dropped (V0155: PAIRING_VALUE condition; value domain of price). K08.a15 kept.
2. **Repeated in a subclass.** Applied. K09.a04 removed, its 6 rows recoded to K08.a12 (value type state machine). K28.a22 state added (V1047, V0486, V0691) and K33.a08 state added (V0691-A12 + former K34.a04, V0021); K24.a03 kept. This reverses Round 9 decision #1 on process state.
3. **Same name, unrelated classes.** Applied. Price, cost and competences held kept (one shared definition for competences held); V1327 cost row flagged; K21.a01 capacity renamed availability and merged with the waiting V1406 availability (two sources).
4. **Function kind.** Applied. No merged code (four axes); function domain (V0984) and function role (V0532) wait as single-source codes; V0718 carrier = REALISATION; V0565 dropped.
5. **Relation types.** Applied: definitions added. Reviewer 1 checked the 15 INFLUENCE rows from a Requirement (V1072, V0313, V1144, V0749, V0616-R06, V0248-R18, V0386-R05, V1028-R02, R05, V0620-R28, V0859-R31, V0563-R08, V1011-R20, V1068-R09, V1409-R08): all describe graded or signed effects (correlations, conflicts, drivers, impacts); none sets a limit, so none is recoded to CONSTRAINS.

Ending condition "every characteristic unique": met with v2.9.

## Round 9 decisions and how v2.8 applies them

Reviewer 2's review of Round 9 (reviewed workbook, 9 Nov 2026): 254 checked rows, 239 OK, 15 Change, 0 Delete (94.1%); C2E 102/102 Agree; no omission recorded. Decisions #2, #4-#8 accepted; #1 and #3 changed.

1. **Two-source codes.** Changed: four added (architecture layer, dispatching rule, newness, size); process state not added, it maps to K08.a12 state.
2. **Kano category.** Accept: K27.a10 (V0924 + V0815).
3. **Risk.** Changed: keep waiting; V0479 risk category and V1200 risk classification are different value sets.
4. **Degree of automation.** Accept: K11.a28 (V1152 + V1011).
5. **Meta-model rule.** Accept; the V0924 is_a to Organizational element deleted.
6. **Customer / provider as roles of any element** (V0519). Accept; codebook note at the final consolidation.
7. **Lineages.** Accept (see the Round 9 rules).
8. **Next.** Accept: v2.8, final consolidation, deck, interoperability track. Ending conditions are not met at the attribute level (4 codes added and 2 merged in iteration 11).

## Redundancy pass and other changes (9 Nov 2026)

Every step is in v28_log.json and in the workbook sheet V28_log. Round 9 own-model relation rows: 332 on a v2.7 relation, 53 on a relation merged earlier, 19 inherited from a more general class pair, 134 on 124 class pairs new in v2.8. Direction conflicts kept for the final consolidation: Actor / VE member firm COMPOSITION (3 / 1 papers); VE member firm / Virtual enterprise COMPOSITION (1 / 13 papers); Process / Lifecycle phase COMPOSITION (1 / 3 papers); VE member firm / Delivery network COMPOSITION (1 / 9 papers).

## Round 8 decisions and how v2.7 applies them

Reviewer 2's review of Round 8 (reviewed workbook, 6 Nov 2026): 255 checked rows, 234 OK, 18 Change, 3 Delete (91.8%); C2E 117/117 Agree; no omission recorded. Decisions #1-#7 accepted; #8: code the last 22 reports (Round 9).

1. **Reified relationships.** Accept. No domain class; V1317 O9 and V0859 O16 removed as objects, kinds coded as relation types; meta-level links deleted.
2. **Two-source codes.** Accept. K08.a18 discipline, K09.a52 reliability, K28.a21 routing pattern added.
3. **Function kind.** Accept: keeps waiting (three value sets).
4. **Data format.** Accept. K40.a08 added (V0696 + V0562).
5. **Lineages.** Accept, with V0620 + V1069 as one group.
6. **Business unit (K24)** for service units and centres. Accept.
7. **Service guarantee** = K27 in the offer, level K11.a27. Accept.
8. **After 120 reports.** Round 9 codes the last 22 included reports with codebook v2.7 / protocol v3.7.

NEW codes: discipline, reliability, routing pattern added; data format merged and added; agreed service life mapped to K05.a05; relationship kind, variability and interaction type dropped; time to market split from brand (waiting).

## Redundancy pass and other changes (6 Nov 2026)

Every step is in v27_log.json and in the workbook sheet V27_log. Round 8 own-model relation rows: 289 on a v2.6 relation, 64 on a relation merged earlier, 13 inherited from a more general class pair, 96 on 88 class pairs new in v2.7. Direction conflicts kept for the final consolidation: Function / Process COMPOSITION (1 / 2 papers); VE member firm / Virtual enterprise COMPOSITION (1 / 10 papers).

- relation inherited: Data / knowledge represents Customer (V0780) -> Data / knowledge represents Actor
- relation inherited: Product excludes Service (V0620) -> PSS element excludes PSS element
- relation inherited: Data / knowledge represents Customer (V0620) -> Data / knowledge represents Actor
- relation inherited: Data / knowledge represents Service (V1317) -> Data / knowledge represents PSS element
- relation inherited: Product acts on Product (V0774) -> PSS element acts on Product
- relation inherited: Infrastructure interacts with Infrastructure (V0774) -> PSS element interacts with PSS element
- relation inherited: Data / knowledge is linked to Product (V0859) -> Data / knowledge is linked to PSS element
- relation inherited: Requirement / goal influences Product (V0859) -> Requirement / goal influences PSS element
- relation inherited: Data / knowledge represents Service (V0244) -> Data / knowledge represents PSS element
- relation inherited: Service interacts with Service (V0244) -> PSS element interacts with PSS element
- relation inherited: Product excludes Service (V1066) -> PSS element excludes PSS element
- relation inherited: Infrastructure supports Function (V0868) -> PSS element supports Function
- relation inherited: Product interacts with Service (V0972) -> PSS element interacts with PSS element

## Round 7 decisions and how v2.6 applies them

Reviewer 2's review of Round 7 (critic workbook, 5 Nov 2026): 214 checked rows, 207 OK, 7 Change, 0 Delete (96.7%); C2E 83/83 Agree; no omission. Decisions #1-#8 accepted, #9 to discuss.

1. **Cost driver.** Accept. K46.a06 added (V0864 + V0240); the V0864 rows on K28 / K33 take K46.a06 in the consolidated data.
2. **Port parameter.** Accept. Merged with the waiting V0707 port value; stays waiting until the V0707 authors are checked.
3. **Service level.** Accept. K11.a27 added (V0589 + V0055).
4. **Lineages.** Accept, with V1144 in the Zhu / Gao line. Engineering characteristics -> K27 kind of (V1028, V0386 recoded).
5. **Problems.** Accept. Three rows recoded K45 same; K45 definition completed.
6. **Digital twin views.** Accept. K40 related + OTHER; K40 definition notes it.
7. **Risk.** Accept. K49 definition completed; TRIGGER Risk -> Event in the relation table.
8. **Business unit.** Accept. K24 definition completed.
9. **Stop at 100 reports?** Discuss; Reviewer 2 leans to option A. Applied as option A for now (reversible).

NEW codes: cost driver added (K46.a06); service depth merged into service level (K11.a27); port parameter merged and waiting; technical target and importance weight mapped to K27.a01 / K27.a04; bidirectional mapped to K17.a04; optional status dropped.

## Redundancy pass and other changes (5 Nov 2026)

Every step is in v26_log.json and in the workbook sheet V26_log. Round 7 own-model relation rows: 260 on a v2.5 relation, 61 on a relation merged earlier, 18 inherited from a relation of a more general class, 97 giving 90 new relations. Opposite has-part / kind-of directions still present: PSS solution / Data / knowledge COMPOSITION (4 / 2 papers); PSS offering / PSS solution SPECIALISATION (1 / 2 papers); PSS solution / Product SPECIALISATION (1 / 1 papers).

- relation inherited: Service has part PSS element (V0048) -> PSS element has part PSS element
- relation inherited: Process interacts with Product (V1050) -> Process interacts with PSS element
- relation inherited: Product has part PSS element (V0655) -> PSS element has part PSS element
- relation inherited: Service has part PSS element (V0655) -> PSS element has part PSS element
- relation inherited: Infrastructure has part PSS element (V0655) -> PSS element has part PSS element
- relation inherited: Service interacts with Service (V0380) -> PSS element interacts with PSS element
- relation inherited: Operator supports Service (V0380) -> Resource supports Service
- relation inherited: Service interacts with Service (V1056) -> PSS element interacts with PSS element
- relation inherited: Platform has part Product (V1056) -> Platform has part PSS element
- relation inherited: Platform has part Service (V1056) -> Platform has part PSS element
- relation inherited: Government / regulator is a kind of Actor (V0365) -> Actor is a kind of Actor
- relation inherited: Service interacts with Service (V0365) -> PSS element interacts with PSS element
- relation inherited: Data / knowledge represents Service (V0359) -> Data / knowledge represents PSS element
- relation inherited: Data / knowledge represents Service (V0634) -> Data / knowledge represents PSS element
- relation inherited: Infrastructure sends flow to Customer (V0634) -> PSS element sends flow to Actor
- relation inherited: Infrastructure sends flow to Customer (V0699) -> PSS element sends flow to Actor
- relation inherited: Infrastructure sends flow to VE member firm (V0699) -> PSS element sends flow to Actor
- relation inherited: Data / knowledge represents Service (V0699) -> Data / knowledge represents PSS element

## Round 6 decisions and how v2.5 applies them

Reviewer 2's review of Round 6 (workbook saved 3 Nov 2026): 187 sampled rows, 178 OK, 9 Change, 0 Delete (95.2%); C2E 88/88 Agree; no omission. Decisions #1-#7 accepted.

1. **V1108 / V1173.** Accept. Counted once wherever sources are counted (failure rate: one source); possible duplicate publication flagged for the PRISMA notes.
2. **Lineages.** Accept. V0962 and V0589 stay independent (shared concept, different authors).
3. **K40 vs K42.** Accept. The description of a situation is K40 (+ REPRESENTS); the situation itself is K42. Definitions of both completed.
4. **Agents.** Accept. Coded by what they represent; definition of PSS element completed.
5. **IPS2 homes.** Accept. Notes on K36.a02 and K05.a04.
6. **Process notations.** Accept. Risk "related" for a marked weakness; definition of Risk completed.
7. **Has-part cycle.** Accept. Only Element group has part PSS element; PSS element has part Element group removed from v2.5 (its papers moved to PSS element is linked to Element group). Interface / Process stays open until the final consolidation.

NEW codes: fidelity added (K40.a07); executor dropped (relation); V0764 TRIZ function types renamed function effect (waiting, not function type).

## Redundancy pass and other changes (3 Nov 2026)

Every step is in v25_log.json and in the workbook sheet V25_log. Round 6 own-model relation rows: 228 on a v2.4 relation, 49 on a relation merged earlier, 15 inherited from a relation of a more general class, 80 giving 70 new relations. Opposite has-part / kind-of directions still present: PSS solution / Data / knowledge COMPOSITION (2 / 2 papers); Offering line / Platform COMPOSITION (2 / 1 papers); Function / Process COMPOSITION (1 / 1 papers); PSS solution / Service SPECIALISATION (1 / 1 papers); PSS offering / PSS solution SPECIALISATION (1 / 1 papers).

- relation removed (cycle): PSS element has part Element group its 2 papers (V0976, V1178) -> PSS element is linked to Element group (OTHER); Element group has part PSS element kept
- relation inherited: Process acts on Service (V0509) -> Process acts on PSS element
- relation inherited: Data / knowledge represents Service (V0509) -> Data / knowledge represents PSS element
- relation inherited: Process acts on Service (V0509) -> Process acts on PSS element
- relation inherited: Product has part Interface (V0962) -> PSS element has part Interface
- relation inherited: Platform has part Product (V0248) -> Platform has part PSS element
- relation inherited: Platform has part Service (V0248) -> Platform has part PSS element
- relation inherited: Data / knowledge represents Service (V0248) -> Data / knowledge represents PSS element
- relation inherited: Requirement / goal influences Product (V0248) -> Requirement / goal influences PSS element
- relation inherited: Customer is a kind of VE member firm (V0651) -> Customer is a kind of Actor
- relation inherited: Customer is a kind of VE member firm (V0651) -> Customer is a kind of Actor
- relation inherited: Data / knowledge represents Customer (V0119) -> Data / knowledge represents Actor
- relation inherited: Product interacts with Service (V1152) -> PSS element interacts with PSS element
- relation inherited: Interface interfaces with Product (V0764) -> Interface interfaces with PSS element
- relation inherited: Customer interacts with Service (V0764) -> Customer interacts with PSS element
- relation inherited: Product has part PSS element (V0764) -> PSS element has part PSS element

## Round 5 decisions and how v2.4 applies them

Reviewer 2's review of Round 5 (workbook saved 2 Nov 2026): 248 sampled rows, 228 OK, 18 Change, 2 Delete (91.9%); C2E 78/78 Agree; no omission. Decisions #1-#7 accepted (the decision column of the saved workbook was empty; taken from the Reviewer 2 note of 2 Nov).

1. **Service Engineering "service".** Accept. K02 PSS solution when the group's "service" includes physical products (V1005, V1043); V1019-O1 (Round 4) to be recoded from K11 to K02 in the consolidated data.
2. **Service Engineering entities.** Accept. PSS element (K08) same, type in K08.a01 element kind; no second parent; V1005-O6, V1043-O8 recoded same, V1019-O9 (Round 4) in the consolidated data.
3. **Model from the authors' own earlier work.** Accept. Rule in protocol v3.4 (point 2).
4. **Same group = one source.** Accept, with Reviewer 2's comment: only process type reaches two independent sources; function type (V0140 is another construct, renamed state change target) and productivity (V0749 qualitative, partly built on Shen et al. 2012 = V1167, scalar) wait; function verb stays apart from action type.
5. **Upgrades.** Accept. No class; upgrade codes wait (closest K09.a46 expected upgrades).
6. **Machining equipment owned or bought as an iPSS.** Accept. K09.a34 sourcing type takes the values owned / bought as iPSS / owned with attachment iPSSs.
7. **Has-part cycles.** Accept. Kept for the Round 6 consolidation; Round 5 supports Element group has part PSS element (11 papers against 2 for the reverse).

## Redundancy pass and other changes (2 Nov 2026)

Every step is in v24_log.json and in the workbook sheet V24_log. Round 5 own-model relation rows: 242 on a v2.3 relation, 59 on a relation merged in v2.3, 9 inherited from a relation of a more general class, 163 giving 130 new relations.

- relation inherited: Product has part PSS element (V0208) -> PSS element has part PSS element
- relation inherited: PSS solution has part Operator (V1005) -> PSS solution has part Resource
- relation inherited: Infrastructure realises Function (V0696) -> PSS element realises Function
- relation inherited: Platform has part Product (V1013) -> Platform has part PSS element
- relation inherited: Product interacts with Service (V1171) -> PSS element interacts with PSS element
- relation inherited: PSS solution has part Operator (V1098) -> PSS solution has part Resource
- relation inherited: Infrastructure has part Product (V1054) -> PSS element has part Product
- relation inherited: PSS solution supports Infrastructure (V1054) -> PSS solution supports PSS element
- relation inherited: Infrastructure has part Interface (V1054) -> PSS element has part Interface
- relation conflict kept: PSS element has part Element group and the reverse 2 / 11 papers
- relation conflict kept: Interface has part Process and the reverse 1 / 1 papers

## Decision 10 revised (29 Oct 2026)

Decision 10 revised (29 Oct 2026, Reviewer 2, after the Round 4 review): contracts between member firms are in the scope of the model and of the engine. The customer contracts with the virtual enterprise for the offering (through the member firm that leads the order); member firms may contract with each other for an order (supply, subcontracting, service or warranty terms between tiers), and a member firm may win a role or a contract by bidding (members bid, the best bid is awarded). Evidence (C10 verdicts as recorded): contracts between firms in V1306 (Round 3), V1172 and V0982 (Round 4), recorded as contradicting decision 10; partly V0467 (Round 2: roles as subcontractors of roles, fees and penalties), V1406 (fixed contracts with business partners) and V1327 (services exchanged between enterprises at a cost) (Round 3); bidding in V1172 and V1306; V0214 and V1067 support the old wording (provider - customer contracts only). Replaces decision 10 of iteration 3 (22 Oct: no contract between member firms) and the delimitation kept in Round 3 (#6) and Round 4 (#5, morning of 29 Oct).

In v2.3: VE member firm is party to Contract (V1067, V1306, V1406), VE member firm contracts with VE member firm (V0982) and Role contracts with VE member firm (V1172) are no longer optional; the definitions of Contract, VE member firm and Role say so. Bidding criteria: V1306 bidding categories wait (NEW capability categories); V1172 adopts its indices from WeBid (V1306), so one source.

## Round 4 decisions and how v2.3 applies them

1. **Configuration constraints.** Accept. No new class: a constraint is a Requirement / goal (K27) with the new attribute constraint type (K27.a08: element - cardinality, existence, option; configuration - require, incompatibility; resource; port). Rules between two elements stay relations on PSS element (PREREQUISITE, EXCLUDES); interface compatibility rules stay INTERFACE_COMPATIBILITY. V0749-O25 recoded kind of.
2. **Two senses of "service component".** Accept. Code by what the component is: made of people, tools or information -> Resource (K33, K34, K40); a unit of service delivered to the customer -> Service (K11). V0707-O5 recoded same (K33).
3. **Value, benefits and sacrifices.** Accept. Perceived value is an Outcome (K50, kind of); new attributes customer sacrifice (K50.a03) and benefits (K50.a04). V1114 Sacrifice and Price become values of customer sacrifice (objects O11, O12 and relations R18, R20, R22 deleted).
4. **Broker and order-specific alliance (V1172).** Accept. The MOSP is a VE member firm acting as broker (decision 15) although it does not produce; the MD alliance is the Virtual enterprise; the order partnership is the Delivery network. First papers for BROKERS, DETERMINES and RESPONDS.
5. **Decision 10 (no contract between member firms).** Accept on the review (decision 10 kept as a delimitation, relations optional), then revised by Reviewer 2 on 29 Oct: contracts between member firms are in scope and bidding is one way to award a role or a contract. Decision 10 revised: the customer contracts with the virtual enterprise for the offering; member firms may contract with each other for an order (V1306, V1172, V0982; partly V0467, V1406, V1327) and may win a role or a contract by bidding (V1172, V1306). The relations are no longer optional: VE member firm is party to Contract; VE member firm or Role contracts with VE member firm. Correction (29 Oct pm): the review comment counted five contradicting reports; the recorded C10 verdicts give three (V1306, V1172, V0982) and three partly (V0467, V1406, V1327); V1067 supports the old wording (provider - user contracts only).
6. **Design properties ("-ilities").** Accept. Attribute of the element when listed as a property (PSS element, inherited), indicator when measured or evaluated; the NEW codes (maintainability, flexibility, reparability, robustness, reliability, visibility, productivity, uptime, problem-solving capability) wait for a second report.
7. **Environmental tools (V1151).** Accept. No new class: Data / knowledge (K40) related until a second report; the legislation part stays Regulation / standard (K52), as a kind of Env_tools.
8. **Requirement levels.** Accept. New attribute requirement level (K27.a09; V1144 value / consequence / attribute, V0749 stakeholder / product-service / support system); the V0749 requirement objects are kept.
9. **Module types and decision levels (V0660).** Change. K13.a01 classification takes the value common (always included, not chosen). NEW decision level dropped: the level is granularity (K08.a06) and who decides is the DETERMINES relation.

## Redundancy pass and other changes (29 Oct 2026)

Every step is in v23_log.json and in the workbook sheet V23_log.

- definition completed: Requirement / goal Need or limit of the customers: with a threshold it is a constraint the configuration must meet (e.g. price not over a limit), with a weight a preference used to evaluate configurations. A constraint (limitation on the values allowed on solution properties, for a correct configuration) is a Requirement / goal with a constraint type (element, configuration, resource, port); rules between two elements stay relations on PSS element (requires, excludes) (Round 4 decision #1). (Round 4 decisions (#1-#4))
- definition completed: Resource Means a process uses, provided by a member firm (or one of its business units) or by the customer: material (spare parts, tools, materials, machinery), information, or people (Operators, the human kind); with capacity, an owner and capabilities. The role the firm plays in a configuration sets the processes it takes charge of, and so where its resources are used (decision 20); a "service component" made of people, tools or information is a Resource: the construct, not the label, decides (Round 4 decision #2). (Round 4 decisions (#1-#4))
- definition completed: Outcome Result or value-in-use the customer perceives from the offering; the value perceived by the customer or the stakeholders (benefits against sacrifices) is an Outcome (Round 4 decision #3). (Round 4 decisions (#1-#4))
- definition completed: VE member firm Firm member of the virtual enterprise; has business units, operators and other resources; takes a role in each configuration, which sets the processes it takes charge of and so where its resources and operators are used; one member firm initiates the VE and determines the demand (the broker when there is one; Round 3 decision #9); the broker may be a firm that does not produce, which takes, pools and releases the orders to the members (V1172, Round 4 decision #4); member firms may contract with each other for an order and may win a role or a contract by bidding (decision 10 revised, 29 Oct 2026). (Round 4 decisions (#1-#4); decision 10 revised (29 Oct 2026))
- definition completed: Contract Agreement fixing obligations, ownership, payment, warranty and risk: between the customer and the virtual enterprise (the offering contract, held through the member firm that leads the order), and between member firms for an order (supply, subcontracting, service or warranty terms between tiers: V1306, V0982, V1172; also V0467, V1406); such a contract may be awarded by bidding (V1172, V1306) (decision 10 revised, 29 Oct 2026; it replaces "no contract between member firms"). (decision 10 revised (29 Oct 2026))
- definition completed: Role Set of responsibilities a configuration assigns to a member firm (general case) or a business unit (one-firm case): designer, manufacturer, logistics provider, service provider (support, maintenance), reconditioner / recycler. A role may be awarded per order by bidding among member firms: the members bid, the winner takes the role (V1172: the winning member becomes project leader), and the leader awards contracts to the best bids for the work it subcontracts (decision 10 revised, 29 Oct 2026). (decision 10 revised (29 Oct 2026))
- attribute added: PSS element.description (K08.a17) value type text (new-code review Merge (Reviewer 2, 29 Oct): one description code for every described object, as for id (K08.a07): V0660 requirement description + V1114 service content description + K36.a08 request description (V1144, V1406))
- attribute added: Outcome.customer sacrifice (K50.a03) value type set (new-code review: Add to v2.3 (Reviewer 2, 29 Oct) + Decisions #3: two reports (V1114 price, inconvenience costs, access time; V0749 price, relationship costs))
- attribute added: Requirement / goal.constraint type (K27.a08) value type enum (new-code review: Add to v2.3 (Reviewer 2, 29 Oct) + Decisions #1: two reports (V1114 cardinality, existence, option, require, incompatibility; V0749 element, configuration, resource, port))
- attribute added: Outcome.benefits (K50.a04) value type set (new-code review: Add to v2.3 (Reviewer 2, 29 Oct) + Decisions #3: value = trade-off of benefits and sacrifices (V0749; V1114 ServiceValue))
- attribute added: Requirement / goal.requirement level (K27.a09) value type enum (new-code review: Add to v2.3 (Reviewer 2, 29 Oct) + Decisions #8: two reports (V1144 value / consequence / attribute; V0749 stakeholder / product-service / support system))
- waiting code added: K27.requirement level -> K27.a09, Round 3 evidence ['V1144'] kept (second report in Round 4)
- adopted evidence: Outcome.customer sacrifice V0749-A34 shown, not counted (adopted from Dong et al. 2011)
- adopted evidence: Requirement / goal.constraint type V0749-A37 shown, not counted (adopted from Shen et al. 2012; Wang et al. 2014)
- attribute merged: Event.request description (K36.a08) -> PSS element.description (K08.a17), scope: every described object (request, requirement, service content) (new-code review Merge (Reviewer 2, 29 Oct 2026): one description code (text) for every described object, as for id (K08.a07))
- attribute values extended: Element group.classification (K13.a01) + common (always included) (Decisions #9 (Change): V0660 common / mandatory / optional module classes)
- NEW code mapped: Interface.orientation (K17.a04) flow direction (V0707, V0749) -> K17.a04 (new-code review Map to existing (Reviewer 2 checks V0707-A11, V0749-A41))
- NEW code dropped: decision level (V0660), attribute parameter (V1019), inputs and outputs (V1114) not added (new-code review Drop: duplicate of granularity and DETERMINES; a slot; FLOW relations (rule 5))
- NEW object mapped: Environmental tool (V1151 Env_tools) Data / knowledge (K40) related (Decisions #7 (Accept): no new class until a second report)
- relation recoded: V1114-R09 PSS offering -> Outcome read as PSS solution -> Outcome (decision 8 (parts, functions, requirements and delivery go with the solution) or decision 5 (the VE provides the offering))
- relation recoded: V1114-R10 PSS offering -> Service read as PSS solution -> Service (decision 8 (parts, functions, requirements and delivery go with the solution) or decision 5 (the VE provides the offering))
- relation recoded: V1114-R12 PSS offering -> Process read as PSS solution -> Process (decision 8 (parts, functions, requirements and delivery go with the solution) or decision 5 (the VE provides the offering))
- relation recoded: V1114-R13 Resource -> PSS offering read as Resource -> PSS solution (decision 8 (parts, functions, requirements and delivery go with the solution) or decision 5 (the VE provides the offering))
- relation recoded: V0907-R01 PSS offering -> Service read as PSS solution -> Service (decision 8 (parts, functions, requirements and delivery go with the solution) or decision 5 (the VE provides the offering))
- relation recoded: V0907-R02 PSS offering -> Resource read as PSS solution -> Resource (decision 8 (parts, functions, requirements and delivery go with the solution) or decision 5 (the VE provides the offering))
- relation recoded: V0907-R12 VE member firm -> PSS offering read as Virtual enterprise -> PSS offering (decision 8 (parts, functions, requirements and delivery go with the solution) or decision 5 (the VE provides the offering))
- relation recoded: V0565-R29 VE member firm -> PSS offering read as Virtual enterprise -> PSS offering (decision 8 (parts, functions, requirements and delivery go with the solution) or decision 5 (the VE provides the offering))
- relation recoded: V0660-R09 PSS offering -> PSS element read as PSS solution -> PSS element (decision 8 (parts, functions, requirements and delivery go with the solution) or decision 5 (the VE provides the offering))
- relation recoded: V0660-R15 VE member firm -> PSS offering read as Virtual enterprise -> PSS offering (decision 8 (parts, functions, requirements and delivery go with the solution) or decision 5 (the VE provides the offering))
- relation recoded: V0982-R02 PSS offering -> PSS element read as PSS solution -> PSS element (decision 8 (parts, functions, requirements and delivery go with the solution) or decision 5 (the VE provides the offering))
- relation recoded: V0982-R25 PSS offering -> Service read as PSS solution -> Service (decision 8 (parts, functions, requirements and delivery go with the solution) or decision 5 (the VE provides the offering))
- relation recoded: V0749-R26 VE member firm -> PSS offering read as Virtual enterprise -> PSS offering (decision 8 (parts, functions, requirements and delivery go with the solution) or decision 5 (the VE provides the offering))
- relation recoded: V0749-R78 Outcome -> PSS offering read as Outcome -> PSS solution (decision 8 (parts, functions, requirements and delivery go with the solution) or decision 5 (the VE provides the offering))
- relation recoded: V1151-R37 VE member firm -> PSS offering read as Virtual enterprise -> PSS offering (decision 8 (parts, functions, requirements and delivery go with the solution) or decision 5 (the VE provides the offering))
- relation recoded: V1151-R38 PSS offering -> Product read as PSS solution -> Product (decision 8 (parts, functions, requirements and delivery go with the solution) or decision 5 (the VE provides the offering))
- relation in scope: VE member firm is party to Contract no longer optional (decision 10 revised) (Reviewer 2, 29 Oct: include contracts between member firms; papers ['V1067', 'V1306', 'V1406'])
- relation in scope: VE member firm contracts with VE member firm no longer optional (decision 10 revised) (Reviewer 2, 29 Oct: include contracts between member firms; papers ['V0982'])
- relation in scope: Role contracts with VE member firm no longer optional (decision 10 revised) (Reviewer 2, 29 Oct: include contracts between member firms; papers ['V1172'])
- relation merged: Process is linked to PSS element (1 papers) -> PSS element supports Process (a generic link beside a specific relation of the same two classes adds nothing)
- relation merged: VE member firm interacts with Customer (1 papers) -> Customer interacts with VE member firm (symmetric relation recorded in both directions)
- relation merged: Service interfaces with Product (1 papers) -> Product interfaces with Service (symmetric relation recorded in both directions)
- relation merged: Product sends flow to Resource (2 papers) -> PSS element sends flow to Resource (same relation on Product, Service: kept once, on PSS element (inherited), as for the attributes)
- relation merged: Service sends flow to Resource (1 papers) -> PSS element sends flow to Resource (same relation on Product, Service: kept once, on PSS element (inherited), as for the attributes)
- relation merged: Service has part Resource (2 papers) -> PSS element has part Resource (same relation on Infrastructure, Product, Service: kept once, on PSS element (inherited), as for the attributes)
- relation merged: Product has part Resource (1 papers) -> PSS element has part Resource (same relation on Infrastructure, Product, Service: kept once, on PSS element (inherited), as for the attributes)
- relation merged: Infrastructure has part Resource (1 papers) -> PSS element has part Resource (same relation on Infrastructure, Product, Service: kept once, on PSS element (inherited), as for the attributes)
- relation merged: Infrastructure has part Data / knowledge (7 papers) -> PSS element has part Data / knowledge (same relation on Infrastructure, Product, Service: kept once, on PSS element (inherited), as for the attributes)
- relation merged: Product has part Data / knowledge (1 papers) -> PSS element has part Data / knowledge (same relation on Infrastructure, Product, Service: kept once, on PSS element (inherited), as for the attributes)
- relation merged: Service has part Data / knowledge (1 papers) -> PSS element has part Data / knowledge (same relation on Infrastructure, Product, Service: kept once, on PSS element (inherited), as for the attributes)
- relation merged: Customer interacts with Product (1 papers) -> Customer interacts with PSS element (same relation on Infrastructure, Product: kept once, on PSS element (inherited), as for the attributes)
- relation merged: Customer interacts with Infrastructure (1 papers) -> Customer interacts with PSS element (same relation on Infrastructure, Product: kept once, on PSS element (inherited), as for the attributes)
- relation merged: PSS solution has part Service (7 papers) -> PSS solution has part PSS element (same relation on Infrastructure, Product, Service: kept once, on PSS element (inherited), as for the attributes)
- relation merged: PSS solution has part Product (5 papers) -> PSS solution has part PSS element (same relation on Infrastructure, Product, Service: kept once, on PSS element (inherited), as for the attributes)
- relation merged: PSS solution has part Infrastructure (2 papers) -> PSS solution has part PSS element (same relation on Infrastructure, Product, Service: kept once, on PSS element (inherited), as for the attributes)
- relation merged: Service realises Function (1 papers) -> PSS element realises Function (same relation on Product, Service: kept once, on PSS element (inherited), as for the attributes)
- relation merged: Product realises Function (3 papers) -> PSS element realises Function (same relation on Product, Service: kept once, on PSS element (inherited), as for the attributes)
- relation merged: Requirement / goal constrains Service (3 papers) -> Requirement / goal constrains PSS element (same relation on Infrastructure, Product, Service: kept once, on PSS element (inherited), as for the attributes)
- relation merged: Requirement / goal constrains Product (2 papers) -> Requirement / goal constrains PSS element (same relation on Infrastructure, Product, Service: kept once, on PSS element (inherited), as for the attributes)
- relation merged: Requirement / goal constrains Infrastructure (1 papers) -> Requirement / goal constrains PSS element (same relation on Infrastructure, Product, Service: kept once, on PSS element (inherited), as for the attributes)
- relation merged: VE member firm provides Service (6 papers) -> VE member firm provides PSS element (same relation on Product, Service: kept once, on PSS element (inherited), as for the attributes)
- relation merged: VE member firm provides Product (1 papers) -> VE member firm provides PSS element (same relation on Product, Service: kept once, on PSS element (inherited), as for the attributes)
- relation merged: Customer acquires / owns Product (1 papers) -> Customer acquires / owns PSS element (inherited: Customer acquires / owns PSS element already says it for every kind of PSS element)
- relation merged: Service has part Function (1 papers) -> PSS element has part Function (inherited: PSS element has part Function already says it for every kind of PSS element)
- relation merged: Service has part Interface (2 papers) -> PSS element has part Interface (inherited: PSS element has part Interface already says it for every kind of PSS element)
- relation merged: Product is linked to Interface (1 papers) -> PSS element is linked to Interface (inherited: PSS element is linked to Interface already says it for every kind of PSS element)
- relation merged: Element group has part Product (1 papers) -> Element group has part PSS element (inherited: Element group has part PSS element already says it for every kind of PSS element)
- relation merged: Service has part Process (1 papers) -> PSS element has part Process (inherited: PSS element has part Process already says it for every kind of PSS element)
- relation merged: Service realises Requirement / goal (1 papers) -> PSS element realises Requirement / goal (inherited: PSS element realises Requirement / goal already says it for every kind of PSS element)
- relation merged: Role provides Service (1 papers) -> Role provides PSS element (inherited: Role provides PSS element already says it for every kind of PSS element)
- relation merged: Service precedes Lifecycle phase (1 papers) -> PSS element precedes Lifecycle phase (inherited: PSS element precedes Lifecycle phase already says it for every kind of PSS element)
- relation merged: Process acts on Product (1 papers) -> Process acts on PSS element (inherited: Process acts on PSS element already says it for every kind of PSS element)
- relation conflict kept: Offering line has part Platform and the reverse both kept (opposite directions in different papers: for Reviewer 2)
- relation conflict kept: PSS element has part Element group and the reverse both kept (opposite directions in different papers: for Reviewer 2)
- relation conflict kept: PSS solution has part Data / knowledge and the reverse both kept (opposite directions in different papers: for Reviewer 2)

## NEW attribute codes waiting for more reports (reuse these names)

| class | NEW code | papers | author terms | note |
|---|---|---|---|---|
| K01 PSS offering | business model strategies | V0571 | V0571: business model strategies per aspect (Customer Segments, Customer Relatio |  |
| K01 PSS offering | incentive | V0749 | V0749: Incentives (proposed to attract customers) |  |
| K01 PSS offering | pricing basis | V0817 | V0817: value-based pricing ... instead of cost-based pricing |  |
| K01 PSS offering | product operator | V0749 | V0749: Product operation |  |
| K01 PSS offering | repair fee inclusion | V1067 | V1067: repair fee included in / excluded from the tool price |  |
| K01 PSS offering | shared use | V1067 | V1067: shared use |  |
| K02 PSS solution | configuration state | V0208 | V0208: As Ordered, As Built, As Maintained, As Reconfigured, As Rebuilt |  |
| K05 Contract | contract renewal terms | V0749 | V0749: Renewal contract characteristics |  |
| K08 PSS element | business relevance | V0924 | V0924: Business relevance type |  |
| K08 PSS element | carbon footprint | V0107 | V0107: Gi,j: The carbon footprint of the jth instance of the ith module |  |
| K08 PSS element | connectivity degree | V0972 | V0972: Independent; Linked; Incorporated |  |
| K08 PSS element | connectivity type | V0972 | V0972: data/physical connectivity ... process connectivity |  |
| K08 PSS element | flexibility | V0749 | V0749: Product flexibility; V0749: Service flexibility |  |
| K08 PSS element | resource consumption | V0107 | V0107: resource consumption (energy consumption and material consumption) |  |
| K08 PSS element | service records | V0691 | V0691: p_RECi: set of accepted service records |  |
| K08 PSS element | style | V0208 | V0208: Product Style (combination of design properties reflecting aesthetic cons |  |
| K08 PSS element | upgrade condition | V0202 | V0202: Upgrade condition |  |
| K08 PSS element | upgrade period | V0202 | V0202: component upgrade properties ... the upgrade time (Year) |  |
| K08 PSS element | upgrade type | V0948 | V0948: Parametric upgrades (structural upgrade) / Functional upgrades (external  |  |
| K09 Product | affordance features | V0571 | V0571: affordance features (structural elements that provide affordances for a c |  |
| K09 Product | age in years | V1402 | V1402: years since manufacture |  |
| K09 Product | brand | V0144 | V0144: Brand: Anycubic |  |
| K09 Product | classification code | V0571 | V0571: United Nations Standard Products and Services Code (UNSPSC) classificatio |  |
| K09 Product | installation date | V1406 | V1406: installation date |  |
| K09 Product | maintainability | V0749 | V0749: Product maintainability |  |
| K09 Product | purchase date | V1406 | V1406: purchase date |  |
| K09 Product | quality | V0055 | V0055: quality (alpha2) | Reviewer 2: at the final consolidation consider one generic quality code with K33.a03 and K11.a22 |
| K09 Product | relative obsolescence model | V1402 | V1402: relative obsolescence (parametric proportional hazard model with househol |  |
| K09 Product | reparability | V0749 | V0749: Product reparability |  |
| K09 Product | resource value | V0868 | V0868: Value: the value of products, components and materials during lifetime or |  |
| K09 Product | robustness | V0749 | V0749: Product robustness (which leads to Product reliability and Availability) |  |
| K09 Product | structure class | V0565 | V0565: body class, oriented transmission class, tighten & seal class, supporting |  |
| K09 Product | time to market | V0144 | V0144: Time to market: 2019-12-19 |  |
| K09 Product | visibility | V0749 | V0749: Product visibility |  |
| K09 Product | weight | V0903 | V0903: product weight |  |
| K11 Service | customer ability enhancement | V0571 | V0571: Enhancement of Customer Ability |  |
| K11 Service | customer satisfaction score | V1388 | V1388: initial customer satisfaction evaluation of each service element v'_jk |  |
| K11 Service | delivery mode | V0563 | V0563: Multi-cooperation linkage rescue; Independent rescue of service provider |  |
| K11 Service | determining factor | V1066 | V1066: determining factors for this convertibility (e.g., hours of operation, si |  |
| K11 Service | ecosystem level | V0365 | V0365: Ecosystem level correlation: ... product/equipment level ... executive li |  |
| K11 Service | efficacy | V0055 | V0055: efficacy (beta3) |  |
| K11 Service | encounter timing | V0571 | V0571: time space: values provided at transactions, at certain times, when reque |  |
| K11 Service | energy consumption | V0853 | V0853: energy consumption ... middle score in the 1-5 scale | V0853: score of a service node (ordinal) and provider energy per unit time (K21 row): pick one home if it recurs |
| K11 Service | industry convergence | V0571 | V0571: Convergence with Various Industries |  |
| K11 Service | interaction basis | V0571 | V0571: Customer Service Interaction |  |
| K11 Service | problem-solving capability | V1114 | V1114: capability to quickly address problems (ServiceAttribute) |  |
| K11 Service | product dependency | V0571 | V0571: Dependency on Product |  |
| K11 Service | productivity | V0749, V1167 | V0749: Service productivity; V1167: Productivity (efficiency and effectiveness o | V0749 partly built on Shen et al. 2012 (= V1167): one source; value types differ |
| K11 Service | provision basis | V1317 | V1317: Services are provided on both as-planned and on-demand bases |  |
| K11 Service | revenue | V0048 | V0048: Si denotes the revenue generated by the ith service module |  |
| K11 Service | service capacity | V0380 | V0380: service capacity S(t) / Sci(t) |  |
| K11 Service | service characteristic kind | V0386 | V0386: installation mode, commissioning mode, training mode, maintenance mode, s |  |
| K11 Service | service support class | V0571 | V0571: Service Supporting Product (SSPP), SSPc, SSPC, SSCp, Service Supporting C |  |
| K11 Service | spare parts inventory level | V0386 | V0386: S-EC3: Spare parts inventory level |  |
| K11 Service | specification rationality | V0244 | V0244: rationality of the operating specifications; rationality of the diagnosti |  |
| K11 Service | uptime | V1114, V1167 | V1114: uptime (ServiceAttribute); V1167: uptime | V1114 and V1167: same authors (one source) |
| K15 Function | action type | V0565 | V0565: rotation action, translation action and other action |  |
| K15 Function | function availability | V0380 | V0380: The function condition A(t) for node Vf could display the function availa | V0380 extends V0565 (same authors): one source |
| K15 Function | function domain | V0984 | V0984: interaction function IF1 ... adaptation functions (a) ... technical functions | **v2.9**: what the function deals with (user interaction, adaptation to the context, technical operation); split from function kind, single source |
| K15 Function | function role | V0532 | V0532: Support function, Requirements fulfillment function, Knowledge feedback function | **v2.9**: role of the function in the PSS; split from function kind, single source |
| K15 Function | function effect | V0764 | V0764: useful function, insufficient function, excessive function, and harmful f | V0764 TRIZ useful / insufficient / excessive / harmful; not function type (V0565) |
| K15 Function | function level | V0620 | V0620: overall function, first-level, second-level, third-level sub-functions |  |
| K15 Function | function parameter | V1019, V1014, V1185, V0766 | V1019: function parameters (FPs) as target parameters of functions: content para | V1019 + V1014: Shimomura / Sakao lineage, one source; V1019 + V1014 + V1185: Shimomura / Sakao lineage, one source; V0766 (Pezzotta et al. with Shimomura): Service CAD lineage, still one source |
| K15 Function | function parameter kind | V1019, V1014, V0766 | V1019: content parameters (CoPs) and channel parameters (ChPs); V1014: Contents  | V1019 + V1014: one source; V0766: Service CAD lineage, still one source |
| K15 Function | function verb | V1005 | V1005: Verb (from the vocabulary) |  |
| K15 Function | machinability | V1069 | V1069: machinability of feature (e.g., 0.8) |  |
| K15 Function | satisfaction mapping | V1043 | V1043: satisfaction mapping of function quality on parameters in the view models |  |
| K15 Function | state change target | V0140 | V0140: change of state of an operand ... or a state change of a PSS element |  |
| K16 Infrastructure | execution control chart | V0774 | V0774: state machine (Execution Control Chart, ECC) |  |
| K16 Infrastructure | processing logic | V1302 | V1302: cloud computing (CC), edge computing (EC), cloud computing to edge comput |  |
| K17 Interface | compatibility | V0707 | V0707: +compatibility () |  |
| K17 Interface | contact type | V0655 | V0655: Contact Type: Physical, Virtual |  |
| K17 Interface | interface configuration | V0655 | V0655: Interface Configuration (EC_EC, EC_SC, EC_PC, EC_E, EC_I, E_E, E_I, I_I,  |  |
| K17 Interface | port parameter | V0707, V0655 | V0707: +value: Double, +maxValue: Double, +minValue: Double, +unit: String; V065 | V0707 port value + V0655 port parameter merged (decision #2); counts as two sources only once V0707 is confirmed not to adopt the Maleki et al. model |
| K17 Interface | port text | V0707 | V0707: +text: String |  |
| K19 Actor | attachment | V0868 | V0868: Attachment: the emotional bond between a resource and a customer |  |
| K19 Actor | incentive | V0868 | V0868: Incentive to participate; Incentive to operate | related to the K01 incentive (V0749) but not the same home; one source each |
| K19 Actor | judgement of value | V0868 | V0868: Judgement of value: assessments of the value of resources based on experi |  |
| K20 Customer | business size | V0780 | V0780: business size |  |
| K20 Customer | data access granted | V0584 | V0584: whether or not the supplier gained access to the customer's machine (data |  |
| K21 VE member firm | IPR ownership | V0299 | V0299: owns intellectual property rights (IPR) on PSS offer |  |
| K21 VE member firm | capability categories | V1306 | V1306: bidding categories (price, production capability, service, reliability, p |  |
| K21 VE member firm | classification code | V1306 | V1306: categorisation (NAICS industry category, UN/SPSC goods and services code, |  |
| K21 VE member firm | energy consumption | V0853 | V0853: energy consumption per unit time | same report and construct as the K11 row (V0853) |
| K21 VE member firm | performance level | V1170 | V1170: Pi is the set of performance levels of partners |  |
| K21 VE member firm | reputation | V1090 | V1090: service reputation |  |
| K21 VE member firm | service behaviour model | V1406 | V1406: service frequency, fine-tuned expertise, dynamic quality profiles, servic |  |
| K24 Business unit | co-location | V0860 | V0860: co-located with the customer |  |
| K27 Requirement / goal | RSP polarity | V0202, V1014 | V0202: positive and negative RSPs; V1014: receiver state parameters (RSPs) (refe | V0202 + V1014: Service Engineering lineage, one source |
| K27 Requirement / goal | domain property type | V0202 | V0202: Domain hypotheses / Domain invariants |  |
| K27 Requirement / goal | goal strategy | V0202 | V0202: three strategies ... improving, maintaining, and reducing |  |
| K28 Process | activity evaluation | V1069 | V1069: E represents the evaluation of activity and there is E ∈ [0, 1] |  |
| K28 Process | agent type | V1137 | V1137: whether an action is performed by a person or a machine |  |
| K28 Process | complexity | V1406 | V1406: complexity (P) |  |
| K28 Process | emotion | V0313 | V0313: Emotion |  |
| K28 Process | execution consequences | V1009 | V1009: consequences |  |
| K28 Process | on-time reliability | V0691 | V0691: REi: reliability of sai completed in time Ti |  |
| K28 Process | planned capacity | V0148 | V0148: Planned capacity per month |  |
| K28 Process | production volume | V1067 | V1067: production volume of mold components V_C |  |
| K28 Process | quality satisfaction | V1327 | V1327: quality satisfaction (Q) |  |
| K28 Process | schedule times | V1327 | V1327: time property T (earliest start ES, earliest finish EF, latest start LS,  |  |
| K28 Process | service request level | V1067 | V1067: service request level (SRL): minimum efficiency guaranteed by the manufac |  |
| K28 Process | success rate | V1038 | V1038: Successful maintenance product rate ... low, middle, and high levels |  |
| K28 Process | urgency level | V1406 | V1406: urgency level (SL) |  |
| K33 Resource | versatility policy | V0615 | V0615: multi-skilled or specialisation |  |
| K34 Operator | credibility | V1028 | V1028: credibility |  |
| K36 Event | failure probability | V0565 | V0565: occurrence probability of failure j of module M_i |  |
| K36 Event | milestone type | V1145 | V1145: synchronise activities ... initiates certain activities on a predefined d |  |
| K36 Event | service status | V1406 | V1406: service status |  |
| K38 Lifecycle phase | time axis length | V0202 | V0202: overall length of each time axis (decided by customers in product-oriente |  |
| K39 Flow | cash-flow category | V0696 | V0696: cash flow type (investments, energy costs, maintenance and other operatin |  |
| K39 Flow | flow characteristics | V0718 | V0718: flow characteristics ... pressure, temperature, humidity |  |
| K39 Flow | pace of flow | V0868 | V0868: Pace of flow: the time it takes for products, components and materials to |  |
| K39 Flow | transport cost | V1038 | V1038: Component transportation unit cost; Maintenance transportation unit cost |  |
| K39 Flow | volume of flow | V0868 | V0868: Volume of flow: the number of products, components and materials that mov |  |
| K40 Data / knowledge | data size | V0978 | V0978: requestSize; responseSize |  |
| K40 Data / knowledge | level of understanding | V0140 | V0140: level of understanding (Level 3: manifestations and assignments definable |  |
| K40 Data / knowledge | life cycle structure | V0696 | V0696: Structure: linear or circular sequence; cross structure |  |
| K40 Data / knowledge | state triple | V1406 | V1406: time-related states (B_t-, B_t, B_t+): history, current and future state  |  |
| K40 Data / knowledge | update rate | V0978 | V0978: updatesPerDay |  |
| K42 Context | PSS attractivity | V0615 | V0615: Attra PSS: PSS Attractivity (on the market), real [0, 1] |  |
| K42 Context | environment state | V1009 | V1009: state of a service environment |  |
| K45 Demand | order time | V0208 | V0208: time |  |
| K45 Demand | problem classification | V0359 | V0359: Open / Closed; Past / Present / Future |  |
| K45 Demand | qualification | V0208 | V0208: qualification, with two values: qualified and unqualified |  |
| K49 Risk | risk category | V0479 | V0479: evaluation and prioritization of the key risks | V0479: list of risk categories (smartness, interoperability, behaviour, profitability); a different value set from the V1200 dimensions (Round 9 decision #3) |
| K49 Risk | risk classification | V1200 | V1200: {source, risk objects, natures, influence sphere, variability and control | V1200 gives classification dimensions (facets), V1011 is adopted (not counted): one source (Round 9 decision #3) |
| K54 Customer segment | profile share | V0615 | V0615: distribution of customers on commercial profiles (α) |  |
| K55 Platform | version | V0616 | V0616: PSS Network diagram versions (Version n, Version n+1) |  |

At the uniqueness check (v2.9): process state -> K28.a22 (with the K28 rows of K08.a12), availability -> K21.a01 (rename, same id); function kind split into function domain (V0984) and function role (V0532), V0718 carrier = REALISATION, function type (V0565) dropped (meta-model). At the end of Round 9: added architecture layer -> K16.a06, dispatching rule -> K24.a05, newness -> K08.a19, size -> K09.a53, Kano category -> K27.a10 (merge), degree of automation -> K11.a28 (merge); mapped process state and availability -> K08.a12; dropped binding rule (multiplicities) and influence centrality (Parameters). At the end of Round 8: added discipline -> K08.a18, reliability -> K09.a52, routing pattern -> K28.a21, data format -> K40.a08.

## Merged or retired attribute ids

- v2.9 (12 Nov 2026): K01.a10 pair price dropped (condition of PAIRING_VALUE); K08.a10 price alternatives dropped (value domain of K08.a09); K09.a04 state -> K08.a12; K34.a04 state -> K33.a08; K21.a01 capacity renamed availability (same id); K28.a05 renamed blueprint area.

- K36.a08 request description -> K08.a17 description (29 Oct 2026, new-code review Merge). Earlier merges unchanged (see codebook v2.1).
