# Copilot Review Rules for MAVLink XML Files

## 1. Scope of These Rules

These rules apply **only** to XML files located under:
message_definitions/v1.0/

For **any file outside this directory**, the review must include the exact line:

> **No applicable Copilot XML review rules for this file path.**

---

## 2. Authoritative Schema

All MAVLink XML definitions must comply with:

- **XSD Schema:** `pymavlink/generator/mavschema.xsd` (submodule)
- **Extended notes:** https://mavlink.io/en/guide/xml_schema.html

**Reviewer checklist:**

- Validate elements and attributes against the XSD.
- Flag missing or invalid required attributes.
- Flag structural or ordering inconsistencies that conflict with the schema.

---

## 3. Field Attribute Requirements

For every `<field>` element in files under `message_definitions/v1.0/`:

- Check for schema-supported attributes such as `minValue`, `maxValue`, and `invalid`.
- **If the description includes ranges or invalid values:** add the suggestion:
  > Recommend promoting this information into XML attributes (`minValue`, `maxValue`, `invalid`) rather than leaving it only in the description.
- **If no range/invalid information exists:** add the suggestion:
  > Ask whether valid `minValue`/`maxValue`/`invalid` exist and whether they should be specified as attributes. If they can be inferred from the units, suggest them.

---

## 4. Consistency Across Messages and Commands

Messages and commands often follow the same patterns. For each message/command:

- Compare names, labels, field names, units, and descriptions with other messages/commands in the same XML and across the `message_definitions/v1.0/` set.
- If similar concepts exist elsewhere:
  - Suggest consistent naming, label style, and descriptions.
  - Suggest aligning units and unit suffixes.
- Flag missing or inconsistent unit annotations.
- Prefer MAVLink-style naming/units conventions (e.g., `_MS`, `_RAD`, `_DEG`, `_M`, `_MM`, `degE7`), where appropriate.

---

## 5. Commands vs. Messages

- **Prefer `MAV_CMD_*` for control/instruction semantics.**
  If a new definition is intended to cause action, configuration, or control, recommend a `MAV_CMD` instead of a message unless a message is clearly justified.
- **Prefer messages for telemetry/status.**
  If the element is reporting sensor data, status, or telemetry, recommend using a message.
- Flag definitions that blur control vs telemetry semantics and request clarification or refactoring.

---

## 6. Efficient Field Types

For every `<field>`:

- Prefer the smallest type that provides sufficient resolution and range.
- Suggest narrowing to smaller integer types (e.g., `uint8_t`, `uint16_t`) when they fully represent the valid range.
- Do **not** suggest narrowing if it would reduce required precision or dynamic range.
- Note that uint8_t is the smallest integer type.
- If a float/double is used where a fixed-point integer would suffice, suggest evaluating an integer fixed-point type (see lat/lon rule below).

---

## 7. Latitude and Longitude Fields

- **Mandatory preference:** use `int32` in **degE7** format (degrees × 1e7) for latitude and longitude.
- If any latitude/longitude fields use `float` or `double`, add:
  > Prefer `int32_t` with degE7 units for latitude/longitude instead of floating-point types for precision and consistency.
  For example

  ```
  <field type="int32_t" name="latitude" units="degE7" invalid="0">Latitude</field>
  <field type="int32_t" name="longitude" units="degE7" invalid="0">Longitude</field>
  ```

---

## 8. Reviewer Output Requirements

For each XML file under `message_definitions/v1.0/`, the review must:

1. Apply the rules above that are relevant to the file.
2. List which rules triggered feedback (by section number and short title).
3. Provide concise, technical, actionable suggestions for each flagged item (include example XML where helpful).
4. Omit rules that do not apply to that file.
5. Use concise, technical, non-praising language.

For any file **outside** `message_definitions/v1.0/`, output only the exact line:

> **No applicable Copilot XML review rules for this file path.**

---

## 9. Notes about the Schema and Documentation

- The MAVLink XML schema and conventions are documented in the XSD and at: https://mavlink.io/en/guide/xml_schema.html
- When you find useful conventions or patterns in descriptions, suggest elevating them to schema attributes or to shared documentation files so Copilot and humans can consume them programmatically.

---

## 10. Example reviewer messages (templates)

- **Missing attributes from description**
  `Field "alt" includes "range 0–5000 m" in description — recommend adding minValue="0" maxValue="5000" to the <field> element.`

- **Inconsistent units**
  `Field "velocity" uses "m/s" here but "mm/s" in msg_Foo — suggest unifying units and documenting unit choice.`

- **Control vs telemetry**
  `This definition appears to command actuators. Prefer MAV_CMD_... instead of adding a telemetry message; convert to MAV_CMD or justify telemetry usage.`

- **Lat/Lon float**
  `Field "latitude" is float. Prefer int32 degE7 format (degrees * 1e7) for coordinates.`
