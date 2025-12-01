---
title: JSON Schema
docname: draft-dusseault-json-schema-latest
category: exp
ipr: none
area: ART
workgroup: JSON
keyword:
  - Internet-Draft
  - JSON
stand_alone: yes
pi: [toc, sortrefs, symrefs]


author:
 -
    title: Editor
    name: Lisa Dusseault
    email: lisa@rtfm.com
 -
    ins: A. Wright
    name: Austin Wright
    email: aaa@bzfx.net

normative:
  RFC3986: URI
  RFC3987: IRI
  RFC8259: JSON
  RFC9110: HTTP Semantics
  XMLNS: "W3C.xml-names"

informative:
  RFC5789: PATCH Method for HTTP

--- abstract

JSON Schema is a media type for describing the structure of JSON data. It supports validating input against the schema, and descriptions of JSON documents; and annotating documents.

--- middle

# Introduction

...

`application/jsonschema+json` is a JSON media type for defining the structure of JSON data. This document specifies four objectives:

* Validation: Describe a set of valid JSON documents, and test if an input is in that valid set.
* Annotation: Describe the meaning of an input, or map an arbitrary input to a structured output.
* Hypermedia: Relate JSON to Web documents and make JSON Schemas available to HTTP APIs.
* Extensibility: Support extensions or revisions to JSON Schema in an interoperable manner.

Schemas are typically written as a collection of requirements, called _keywords_, listed as properties in a JSON object. Keywords filter JSON values by various traits such as type (number, array, etc), value (minimum, regular expression, etc), sub-values (matching on specific object properties or array items), boolean combinations (one-or-more matches), recursion, and more.

Humans can use JSON Schema as a cross-platform language for writing requirements of JSON documents, and constructing instances of these documents. Machines can use JSON Schema to describe to each other the formats that they expect JSON to be in, and optimize for these requirements.



## Notational Conventions

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL
NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED",
"MAY", and "OPTIONAL" in this document are to be interpreted as
described in BCP 14 {{!RFC2119}} {{!RFC8174}} when, and only when, they
appear in all capitals, as shown here.

This document uses ABNF as defined in {{!RFC5234}} and imports grammar rules from {{!RFC7230}}.

For brevity, example HTTP messages may add folding whitespace,
or omit some headers necessary for message transfer.



# Validation

A JSON Schema document (a _schema_) defines a grammar that describes a language of JSON documents:
That is, it describes a set of JSON documents by providing rules that describe if some document is or is not within the set.
The largest possible set is the set of all possible JSON documents (all documents that are valid `application/json`).
The smallest possible set is the empty set.

A _validator_ (also known as an _acceptor_) is a function that tests if an _input_ is in the valid set by evaluating rules found in a schema, and it _accepts_ or _rejects_ the input, depending on if it passes those rules. An accepted input is said to be an _instance_ of the schema, and a rejected input is said to be a _violation_ of the schema. Additionally, for interoperability, a schema may indicate that it didn't understand all of the instructions with an _indeterminate_ result: A result where an input is not necessarily rejected, but is missing acceptance by one or more unrecognized keywords.

Nested values are supported by rules that describe subsets of the input, for example, an array item at a particular offset, a property with a particular name, or every array item in the input. The schemas that are nested within a keyword like this are called _subschemas_. Recursion is made possible by using URI references back to a parent schema, using the "$ref" keyword.

It is possible to validate non-JSON documents with a schema when paired with an equality function or serialization function that equates non-JSON input to JSON input. Any value which can be serialized as JSON, or can be compared for equivalence to JSON, may be validated.



# Annotation

A JSON Schema may also describe arbitrary output to accompany an "accept" result. This includes uses such as describing the meaning of properties, relationships between data, or hyperlinks. Annotation output is only defined over instances (accepted inputs).

Annotations do not necessarily describe any arbitrary input accepted by the schema; it might only match documents specifically known to be in the profile of the given schema. That is, the output is only as "true" as the input.

Annotations may abstractly describe a property across the whole language of values. For example, the "default" keyword is only meaningful when you want to construct a value that _will_ be an instance of some schema, even though you don't know what that value is yet, exactly.

Annotations may also be computed from specific inputs. At the minimum, the output will be a set of tuples, each relating an annotation keyword to a value within the instance.

Evaluation for annotations is highly configurable; applications may be configured to return information based on the application's needs, such as limiting output to certain annotation keywords, and other features to enhance organization and performance.



# Evaluating a JSON Schema

A schema MUST be a boolean or an object.

Validators necessarily need to parse the schemas to be used before evaluating input. A schema must be scanned for keywords, subschemas, and schema references, recursively.

Validators may differ in the features they support, so different functionality may or may not be possible depending on the functionality supported by the validator and features used in the schema. Keywords whose names are unrecognized, or whose value is not within the required range, are treated as unrecognized keywords, and handled specially for forward compatibility and interoperability reasons.

A validator may stream the input and provide intermediate results, and emit rejections and annotations before reaching the end of the input.
In addition to reporting the validity, a validator may be configured to report the sources of and reasons for the rejections;
and if so, configured to stop reading input at the first rejection, or to enumerate as many as possible.

If the schema is the JSON boolean `true`, this represents the set of all JSON documents.
Likewise, the empty set is described by the schema which always rejects, notated as `false`.

Non-trivial sets are described using a JSON object, where each property in the object represents a separate evaluation function.
Each property in the schema with a defined meaning is called a "keyword".

Keywords may be classified as assertions (also known as validation keywords: keywords which may potentially reject), annotation keywords (keywords which produce annotations or output), and/or other types of keywords that produce other kinds of output beyond the scope of this document. Keywords may also be parameters, which means they have no effect by themselves, but may be read by other keywords.

Subschemas and nested values are "context-free"; the relevant input and subschema are evaluated as an input by itself and as the schema itself.

Any subschemas found inside keyword values are potential targets for being referenced with "$ref".

When dereferencing "$ref", it is acceptable to define (import) a schema that itself has an undefined $ref target, however such a schema might not be able to consume input until the referenced target is defined.

Each keyword is defined with a value that must be within some domain.
Keywords whose values are outside of the domain are treated as unrecognized keywords (the same as an unrecognized keyword name) (or: unrecognized keyword names have an empty domain).
Keyword names are case-sensitive.

## Environment Properties

The environment keywords are those which affect the evaluation of the entire schema, and potentially all other keywords. These keywords start with "$".

These keywords can affect evaluation simply by existing, even if there is no input. These keywords MUST NOT be ignored, an unrecognized environment keyword MUST cause the whole evaluation to be indeterminate.

## Naming Properties

Properties that satisfy the NCName pattern {{!XMLNS}} are standardized properties. Their behavior is defined in this specification, or as listed in a standard registry. Validators MUST implement the keywords listed in "Core Keywords", and MAY implement any other keywords in the registry.

Properties that match the URI pattern from  {{RFC3986}} are user properties, and may be defined by the party with authority for that URI, for general use.

Validators SHOULD normalize URIs according to {{RFC3986}}. Since some normalization operations are scheme-specific, not every validator can be expected to implement every URI normalization; so schemas SHOULD be written only with normalized URIs or IRIs.

An example of a schema with a standard property and a user property:

~~~json
{
  "type": "number",
  "http://example.com/kw/distance": 60
}
~~~



## URI References and Base

Unless otherwise specified, all URI references are resolved to a URI against the base URI as specified in RFC 3986. The "$id" keyword sets the base URI.

Using a URI does _not_ imply that the target should be downloaded. Generally, URIs are used as an identifier for naming schemas, rather than as a locator to download the schema; validators should already have access to the necessary schemas. Applications SHOULD NOT dereference schemas over the network, unless the style of application demands it (e.g. RESTful applications and other generic user-agents). As a general rule, validator functions SHOULD NOT have I/O access beyond configuration, JSON input, and result output. (See [Usage in Hypermedia] and [Security Considerations] for more information.)



## JSON equivalence

For any given schema, two JSON documents that represent the same value MUST produce the same validation result. According to {{RFC8259}}, whitespace and character escapes are equivalent. Additionally, the order or repetition of keys in an object, and different encodings of a number on the real number line, may also be ignored. For JSON Schema purposes, two JSON documents are JSON-equivalent if they meet the following conditions:

* They are of the same type (object, array, number, string, boolean, null);
* Two objects have the same properties where each key has a corresponding property with an equal key and value in the other (so that any order is equal, but the behavior of two properties with a repeated key is undefined);
* Two arrays have JSON-equivalent values item-for-item;
* Two strings encode the same sequence codepoint-for-codepoint;
* Two numbers that numerically compare the same;
* Both are the same value of true, false, or null.

The following changes retain JSON-equivalence, and therefore do not change the validation result or annotation output:

* Whitespace and indentation (outside of a string)
* Use of backslash escapes (e.g. "A" and "\u0041" are JSON-equivalent)
* Ordering of properties in an object
* Changes to a number that neither increases nor decreases its value (leading or trailing zeros, or encoding in decimal vs. scientific notation)

These distinctions MUST NOT affect the validation result. However, these MAY be distinguished by other mechanisms, e.g. by a _linter_. It is possible to use JSON Schema to specify linter rules, as long as linter violations are reported separately, but the specifics are outside the scope of this document. This equivalence scheme may also be relaxed in revisions to this document, to accommodate keywords that wish to distinguish differences such as precision of numbers, ordering of properties, or properties with duplicate keys, which are technically permissible for parsers to distinguish.

JSON equivalence may simply be called "equality" when the context suggests the JSON has been normalized, or that these differences are otherwise not supposed to be distinguished.

Under this equivalence scheme, the terms "JSON value", "JSON text", "input", and "JSON document" are interchangeable. The term "JSON document" is preferred here to emphasize the role of JSON Schema in Web protocols.



## Fragment Identifiers

A JSON Schema document may be associated with an absolute URI (a full URI without a fragment). A URI with a fragment may be used to specify a subschema within the document.

There are two classes of fragments to do this: Property paths, and anchors.

## Dereferencing and Identifying Schemas

Only subschemas that have been parsed as such are surfaced as a possible reference target. Subschemas that are buried inside unrecognized keywords are opaque to the validator, and cannot be referenced by their "$id" or "$anchor".

## Static vs. Runtime Schema Validation

Sometimes a keyword is used in a location where it would never be evaluated, usually because it is isolated in $defs, or because it is in a conditional branch that is not evaluated for some inputs.

If a validator cannot guarantee that all results will be determinate, then it may note this and/or refuse to evaluate inputs; this is called "static schema validation".

A validator may also attempt to evaluate input despite occasional indeterminate results; this is called "runtime schema validation". When dynamically validating an input, unrecognized keywords produce an "indeterminate" result. When logically combining multiple results, "reject" overrides "indeterminate", since "indeterminate" is only an alternative to an "accept" result. This has the effect of preserving rejections in spite of unrecognized keywords, but not accepting the document if there's no rejections.

Validators may opt to only support static schema validation or runtime schema validation for practical reasons. Validators that do not wish to offer the "indeterminate" result may opt to only statically validate the schema. They may also offer a choice of behavior to applications, who may prefer for one behavior or the other.

## Acceptance contingent on unknown keywords with "Indeterminate"

When all of the keywords understood by the validator accept the input (no rejections were produced), but there's still some keywords whose behavior is unknown, it's possible the schema intended to accept the input, but this is contingent on what those unknown keywords have to say. This situation is distinguished by the "indeterminate" result.

An indeterminate result may suffice where the schema serves convenience rather than security. For example, indeterminate acceptance may suffice when checking a form for errors before submission, if the recipient will perform a complete check later. In this case, acceptance is not required, but testing for rejections can prevent a needless roundtrip to the server.

Indeterminate acceptance is only possible when the entire input has been parsed for rejections; a validator that stops parsing input at the first indeterminate result has not ruled out an rejection further along the input.

## Validation Results

At a minimum, a validator MUST distinguish if an input is accepted, rejected, indeterminate (no known rejections, but not accepted either), or otherwise errors (no input was read, validation cannot be started).

A validation result may also include the rejections raised during the validation of the input. In this case, it MUST distinguish if the list of rejections is closed (capped), because the whole input was read, or open (uncapped), because validation stopped before the end of the input was reached.

## Annotation Results

Annotations from a schema are only defined over the instances of the schema; no annotations are provided for inputs that are rejected by the schema.

Annotations emitted incrementally as input is parsed, before the end, are contingent on the input being accepted. If the input is at any point rejected, this nullifies all of the annotations emitted based on that input.

Validators may offer mechanisms to filter output, and ignore annotation keywords based on criteria.

## Regular Expressions {#regexp}

Regular Expressions in JSON Schema are a subset those strings that can be passed to a new ECMAScript RegExp instance with the "u" flag. They omit the quoting slashes. Unless otherwise specified, they are not anchored at the start or end. The following subset of ECMA-262 regular expressions MUST be supported:

* Literal characters
* Repetition with `?` `+` `*` `{,}`
* Groups with `()` `(:?)`
* The character classes `\d` `\D` `\s` `\S`
* Character classes with `[]`
* Inverse character classes with `[^]`
* Start/end anchors with `^` `$`
* Backslash escapes of special characters (note these backslashes must themselves be escaped to encode in JSON strings)

Additional features from ECMA-262 regular expressions MAY be supported. Regular expressions with character classes or escapes not supported by the validator MUST be treated as unrecognized.

# Core Keywords

A certain set of core keywords MUST be implemented; indicating support for the "application/jsonschema+json" media type implies that schemas which limit themselves to these keywords are guaranteed a definite answer.

These keywords can describe any possible context-free subset of JSON. It also provides a simple foundation for some of the most common features used in Internet protocols and file formats.

These core keywords are further listed as environment, reserved, validation, or annotation keywords.

## Environment

Environment keywords must be read before other keywords may be evaluated, as they are capable of impacting the behavior of other keywords.

### "$anchor"

The "$anchor" keyword provides an identifier usable in the fragment of a URI of this schema document.

### "$base"

[TODO: do we need a keyword to set only the base, without setting the document URI?]

### "$id"

This keyword assigns a URI to the document by which it may be referenced.

The value of this keyword MUST be an absolute IRI (full IRI without a fragment) or an IRI Reference without a fragment {{RFC3987}}.

If the "$base" keyword is not specified, it also sets the base URI of the document. As specified in {{RFC3986}}.

Validators must consider the possibility of different schemas claiming the same URI. Implementations should prevent schemas from different parties from being able to overwrite each other's schemas; unless the application calling the validator specifically imports those schemas. The authority component of the URI should be used to assist in distinguishing parties. For more information see Security Concerns.

## Reserved

These keywords do not by themselves affect validation or annotation, but are provided for authoring convenience.

### "$defs", "definitions"

This keyword provides a location to place schemas that may be referred to using "$ref" from other locations. It is parsed as an object containing subschemas, but it does not produce any output, and does not by itself affect the output.

### "$comment"

This keyword is entirely ignored, and may be used to place notes about how the document has been authored. The contents of this keyword MUST NOT affect validation results or annotations in any way. As a guideline, if the whitespace has been normalized out of the document (e.g. by the JSON parser), then so should this keyword.

### "$halt", "halt"

These keywords are permanently undefined, and may be used by schema authors to test for behavior when a validator encounters an unrecognized keyword.

## General Validation

General validation keywords may reject any type of input.

### "type"

The value of this keyword MUST be either a string of a type name, or an array of strings which are type names. Array items MUST be unique.

A type name MUST be one of the six primitive types ("null", "boolean", "object", "array", "number", or "string"), or "integer" which matches any integer (an alias for `"type": "number", "multipleOf": 1`).

If the parameter of this keyword is a string, then an input accepts if the type of the input matches the type represented by the value of the string.

If the parameter of "type" is an array, then an input accepts if its type matches any of the types named by the strings in the array.

### "const"

The value of this keyword may be any value.

This keyword accepts if the input is equal to the keyword value.
It functionally equivalent to an "enum" with a single value.

### "enum"

The value of this keyword MUST be an array.
This array SHOULD have at least one element.
Elements in the array SHOULD be unique.

This keyword accepts if the input is equal to any of the items of the keyword value.

Elements in the array might be of any type.

### "$ref"

The keyword value MUST be a string that forms a URI Reference.

The "$ref" keyword dereferences the schema at the provided URI, then evaluates the input against that schema.
It is only defined for those URIs that resolve; an unrecognized URI causes an indeterminate result.

The target document MUST be an `application/jsonschema+json` or something semantically compatible, including JSON Schema keywords.
This means it must be possible to convert the target to a JSON Schema in a well-defined way.
If the target provides validation and annotation results from an input, but not in terms of JSON Schema keywords, use the "format" keyword (below).

### "format"

The value of this keyword MUST identify a format (NCName or URI).

The "format" keyword allows authors to specify validation against a preset, external rule. It is similar to the "$ref" keyword in that it calls out to an outside definition, the difference is that it has many predefined values, and does not accept relative URI references, only full URIs.

\[ Alternatively, consider it a variation of $ref that permanently resolves URI references against `urn:json-schema:format:/` \]

These values are defined in section XX. Builtin Formats.
unrecognized values are outside the domain of the keyword, and raises an indeterminate result.

This keyword may reject regardless of the type of input, subject to how the format is defined.
A variety of type-specific keywords are also available: "stringFormat", "numberFormat", "arrayFormat", and "objectFormat".
These keywords will only reject within the corresponding type of input.

Any party may name a format with a URI (under the party's authority). Validators may take, as a runtime option, an arbitrary mapping of format URIs to validation functions. The exact mechanism is environment-specific and outside the scope of this document.

## Boolean Logic Keywords

Logic keywords evaluate the input against multiple sub-schemas, aggregating the results to a single result.

### "allOf"

The "allOf" keyword evaluates the input against every subschema passed as array items in the keyword value, and passes through the evaluation result of each.

This means it accepts when all of the subschemas accept, aggregating the annotations from all. It rejects when any of the subschemas reject. This is a similar behavior as combining all of the keywords into a single schema, when possible.  An "allOf" without any subschemas always accepts (it is vacuously true).

### "anyOf"

The "anyOf" keyword accepts when one or more of the subschemas accept, and aggregates the annotations from all subschemas that accept. It rejects if all of the subschemas reject. An "anyOf" without any subschemas always rejects (it is vacuously false).

### "oneOf"

The "oneOf" keyword accepts when exactly one subschema accepts, and it passes the annotations from this subschema. If no subschema accepts, or if strictly more than one accepts, then it rejects. A "oneOf" without any subschemas always rejects (it is vacuously false).

Todo: Remark on how to report rejections from this keyword.

### "not"

The "not" keyword accepts exclusively when the subschema rejects, and vice-versa. It cannot produce annotations.

### "if" / "then" / "else"

Either the "then" or the "else" schema is evaluated, and the other ignored, depending on the validation result of "if". The "if" keyword itself does not reject and does not produce annotations.

When the "if" subschema accepts the input, the "then" keyword evaluates the input, and the "else" keyword is ignored.

When the "if" subschema rejects the input, the "then" keyword is ignored, and the "else" keyword is evaluates the input.

### "accept"

The "accept" keyword ignores the validation result from the subschema and always accepts. It passes through annotations, if any.

It provides the same behavior as using a single item in an "anyOf" keyword. It is useful for working with annotations.

### "reject"

The "reject" keyword ignores the validation result from the subschema and always rejects. It never produces annotations.

It is mostly useful used when combined with "not" to test for functionality.



## Object Validation

Object validation keywords may reject inputs that are objects; non-object inputs are always accepted.

### "properties"

The value of this keyword MUST be an object, whose values are a schema (the subschemas describing the respective properties of the input).

For every property that exists in both the input and the keyword value, the input property is evaluated by the corresponding subschema, and passes the result through.

### "patternProperties"

The value of this keyword MUST be an object, whose property names are regular expressions and whose values are a schema (the subschemas describing matching properties of the input). The syntax for regular expressions is given in {{regexp}}.

For every regular expression that matches a property name in the input, the corresponding property value is evaluated against the respective subschema, and the evaluation results are passed through.

### "additionalProperties"

The value of this keyword MUST be a schema.

For every property in the input which was not matched by another object validation keyword (including "properties" and "patternProperties", but excluding "propertyNames"), the property value is evaluated against the subschema in this keyword value.

### "propertyNames"

This keyword evaluates the name (key) of every property against the subschema provided as the keyword value. The input of this evaluation will always be a string, as there is no other type of property name.

When reporting violations of this keyword, the property path should include the property name, with the understanding this is referring to the key of the property, not the value of the property.

### "minProperties", "maxProperties"

The value of these keywords MUST be a non-negative integer.

When the input is an object, these keywords restrict the number of properties to having an inclusive lower and upper bound (respectively).

### "required"

The property names of the input may only be one of the.

### "dependentRequired"

TODO - section needs description and definition

### "objectFormat"

The value of this keyword MUST identify a format (NCName or URI).

This keyword specifies a format that will be evaluated over object inputs. See "Formats" below for evaluation.

No values are builtin.

### "dependentSchemas"

TODO - section needs description and definition

### "propertyDependencies"

TODO - section needs description and definition

## Array Validation

Array validation keywords only reject inputs that are arrays.

### "items"

TODO - section needs description and definition

### "prefixItems"

TODO - section needs description and definition

### "maxItems"

This keyword rejects arrays with more items than the specified value.

Providing a value of `0` will reject an input with any nonzero number of items.

### "minItems"

This keyword rejects when the input is an array that's closed with strictly fewer items than the number provided.

Providing a value of `0` will never reject.

### "concatArray"

The value of this keyword MUST be an array of schemas.

This keyword accepts when there exists some way to slice the input into multiple arrays, such that each slice is accepted by the corresponding subschema. It enables regular-expression-like behavior, but for items in an array instead of characters in a string.

### "repeatArray" / "minRepeatArray" / "maxRepeatArray"

The value of this keyword MUST be a schema.

This keyword accepts when there is some way to slice the input into any number of arrays, such that each slice is accepted by the subschema. It serves a similar purpose that the `*` operator serves in regular expressions.

If "minRepeatArray" or "maxRepeatArray" is specified, then the number of repeats must meet the given bound.

### "arrayFormat"

The value of this keyword MUST identify a format (NCName or URI).

This keyword specifies a format that will be evaluated over array inputs. See "Formats" below for evaluation.

No values are builtin.

### "contains" / "minContains" / "maxContains"

Rejects if none of the items in the array matches the given subschema.

### "containsItem" / "minContainsItem" / "maxContainsItem"

Alias for "contains"?

### "containsValue" / "minContainsValue" / "maxContainsValue"

Rejects if none of the properties in the object has a value that matches the given subschema.

## String Validation

String validation keywords only reject inputs that are strings.

### "maxLength"

This keyword rejects strings whose length exceeds the given keyword value.

The value MUST be a non-negative integer.

### "minLength"

This keyword rejects strings whose length is strictly lower than the given keyword value.

The value MUST be a non-negative integer.

### "pattern"

This keyword specifies a regular expression.

The value MUST be a string. For the syntax of the keyword value, see {{regexp}}

### "stringFormat"

The value of this keyword MUST identify a format (NCName or URI).

This keyword specifies a format that will be evaluated over string inputs. See "Formats" below for evaluation.

## Number Validation

### "multipleOf"

The value of this keyword MUST be a positive (nonzero) number.

Rejects if the input is not an integer multiple of the keyword's value.

Implementations MUST support integer exponents of 10 (e.g. 100, 0.01). Implementations MAY support other numbers.

### "maximum"

The value of this keyword MUST be a number.

Rejects if the input is a number strictly greater than the keyword value; it accepts numbers of the keyword value or less.

### "exclusiveMaximum"

The value of this keyword MUST be a number.

Rejects if the input is a number equal to or greater than the keyword value; it accepts numbers strictly less than the keyword value.

### "minimum"

The value of this keyword MUST be a number.

Rejects if the input is a number strictly less than the keyword value; it accepts numbers of the keyword value or greater.

### "exclusiveMinimum"

The value of this keyword MUST be a number.

Rejects if the input is a number equal to or less than the keyword value; it accepts numbers strictly greater than the keyword value.

### "numberFormat"

The value of this keyword MUST identify a format (NCName or URI).

A subset of the "format" keyword that only evaluates numbers. See "Formats" below for evaluation.

The value as well of the syntax is available to these formats; for example, a number format could choose to only accept numbers in scientific form, or numbers with a decimal point or negative exponent.

No values are builtin.

<cref>Potentially reference [XSD number types](https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/datatypes.html#built-in-datatypes), which comprehensively describes most machine number limitations</cref>

## Annotation

Annotation keywords never reject any inputs, but only produce annotations.

### "title" {#kw-title}

Provide a localized value labeling the input, similar in purpose to the key/names of a property in an object, but more flexible with respect to rename.

### "description"

Provides a description of how the value is to be generated or used.

### "default"

This specifies a sensible default value for creating new instances of the schema. Values of this keyword do not have to be valid against the schema, but should need minimal editing to make them valid. For example, users may need to fill in required fields before the input becomes valid.

Since a keyword can't do anything until the instance exists, it usually not very meaningful. To designate behavior of a property that is undefined, use "defaultProperties".

### "defaultProperties"

Specifies if the input is an object and it is missing any of the given properties, the value will have the same behavior as if the value is filled in by the corresponding property in the keyword value.

~~~json
{ "defaultProperties": { "port": 80 } }
~~~

This schema specifies that the instances `{}` and `{"port": 80}` are behaviorally equivalent to some application.

### "deprecated"

Indicates that the presence of this value is disfavored, in some capacity. The value of this keyword may be a description of the situation.

### "examples"

The value of this keyword MUST be an array or an object.

An array is used to list off unlabeled examples, in no particular order, as array items.

An object is used to provide arbitrarily named examples; the name in the property key, and the example in the property value.

Examples are usually expected to be valid instances, but this is not strictly required.

### "propertyOrder"

An ordered array of property names, which describes a canonical ordering of properties when the input is an object, but without requiring that the input match the order.

## Formats

Format keywords allow an input to be evaluated against some external definition, schema, or specification that is not necessarily a JSON Schema. All of the format keywords share the same values, and different keywords evaluate different types of input, such as only strings.

The value of a format keyword MUST be a (full) URI, or an NCName. A full URI indicates a user-defined value. An NCName specifies a builtin or otherwise standardized format defined in the JSON Schema Formats registry.

The values in this section MUST be implemented.

All of the formats defined in this section are string formats; validating other types will reject.

date-time
date
time
: These formats are as defined in RFC 3339.

duration
: As defined in [reference]

email
: As defined in [reference]

idn-email
: As defined in [reference]

hostname
: As defined in [reference]

idn-hostname
: As defined in [reference]

ipv4
: An IPv4 address according to the "dotted-quad" ABNF syntax as defined in RFC 2673, section 3.2 {RFC2673}.

ipv6
: An IPv6 address as defined in RFC 4291, section 2.2 {RFC4291}.

uri
uri-reference
: These formats are as defined in RFC 3986.

iri
iri-reference
: These formats are as defined in RFC 3987.

uuid
: A UUID as defined in RFC 4122.

uri-template
: A URI Template as defined in RFC 6570.



# Usage in Hypermedia

JSON is widely deployed in HTTP, especially between APIs and robots (automated clients).
This section describes how to use JSON Schema to enhance processing of JSON documents in a more RESTful
manner, leveraging practices that support media types and Web linking.



## Describing Instances over HTTP

A schema's URI is not necessarily a network-locatable URL, but may be any URI or IRI that serves as a unique identifier.
To provide the location to download a schema, instances may provide a link using the "describedby" link relation,
as defined by {W3C.powder-dr}, section 8.1.

In HTTP, such links can be attached to any response using the
Link header. An example of such a header would be:

~~~http
HTTP/1.1 200 OK
Content-Type: application/json
Link: <https://example.com/my-hyper-schema>; rel="describedby"
~~~



## Storing Schemas on the Network

In general, JSON Schema assumes that all schemas are immediately available to the validator, and that the only input is the JSON being evaluated.
Providing validators network or filesystem access is outside the scope of evaluating JSON Schema documents and JSON input.

Even though schemas may use URIs to reference other schemas,
network or filesystem access is not part of the validation process.
Typically, the schemas are hard-coded in an application, or otherwise gathered in advance, depending on the type of application.
In this case, validators SHOULD expect all the necessary schemas to be supplied before evaluating any input.

If the application isn't designed to work with a particular schema in advance, but receives a link to the schema,
then it may be appropriate to download other schemas by treating "$ref" as a hyperlink.
This involves mixing schemas from different authorities, and must be handled with care; see Security Considerations below.



## Schemas as Hypermedia

A certain exception exists in the case of hypermedia systems, and other networked applications, which may embed JSON Schema documents.
In these cases, it's appropriate to recursively download schemas or dereference their URI, prior to invoking the validator.

Misbehaving clients can cause problems for server
maintainers if they download a schema over the network more frequently than
necessary, when it's instead possible to cache a schema for a long period of time.

HTTP servers SHOULD set long-lived caching headers on JSON Schemas.
HTTP clients SHOULD observe caching headers and not re-request documents within
their freshness period.
Distributed systems SHOULD make use of a shared cache and/or caching proxy.

Clients SHOULD set or prepend a User-Agent header specific to the JSON Schema
implementation or software product. Since symbols are listed in decreasing order
of significance, the JSON Schema library name/version should precede the more
generic HTTP library name (if any). For example:

~~~http
User-Agent: my-app/42.2.718 spiffy-json-validator/3.1.4 curl/7.43.0
~~~

Clients should consider carrying a "From" header, so that server
operators can contact the owner of a potentially misbehaving script.

Downloading schemas from untrusted parties carries special considerations not often considered,
see Security Considerations below for guidance.



# Registrations

## application/jsonschema+json media type

The `application/jsonschema+json` media type specifies a JSON Schema.

~~~ abnf
xxx-document = JSON-text
~~~



## JSON Schema Keywords registry

Specification Required. When being considered for addition, keywords must follow the guidelines in this specification, particularly separation of concerns (rejections should be divided into as many separate keywords as possible).

When possible, the format name should match the production name in the specification. Varying from the name of the grammar production must be accompanied with an excuse. If necessary, adjustments may be made, like lowercasing characters or substituting whitespace or special characters with dashes. Shortening the name because the original is too lengthy is not a sufficient excuse.

### Registration Guidance

Keywords SHOULD be context-free.

Keywords MUST NOT depend on external input beyond the scope of the schema, or any realtime conditions. Schemas may describe "how" to verify against outside input (see "multi-stage validation"), but this is outside the scope of validation itself.


# Security Considerations

Both schemas and instances are JSON values. As such, all security considerations
defined in {{RFC8259}} apply.

Instances and schemas are both frequently written by untrusted third parties, to be
deployed on public Internet servers.
Validators should take care that the parsing and validating against schemas does not consume excessive
system resources.
Validators MUST NOT fall into an infinite loop.

A malicious party could cause an implementation to repeatedly collect a copy
of a very large value as an annotation.  Implementations SHOULD guard against
excessive consumption of system resources in such a scenario.

Servers MUST ensure that malicious parties cannot change the functionality of existing schemas
by uploading a schema with a pre-existing or very similar "$id".
Servers MUST take care to preserve the authority information, that is, the privileges that an author of a particular schema has.
Schemas can generally define any URI for their own use, but they SHOULD NOT be able to redefine a URI outside this scope.
that malicious parties cannot change the functionality of

Individual JSON Schema vocabularies are liable to also have their own security
considerations. Consult the respective specifications for more information.

Schema authors should take care with "$comment" contents, as a malicious
implementation can display them to end-users in violation of a spec, or
fail to strip them if such behavior is expected.

A malicious schema author could place executable code or other dangerous
material within a "$comment".  Implementations MUST NOT parse or otherwise
take action based on "$comment" contents.



--- back



# Contributors

- Kris Zyp conceptualized the fundamental design of JSON Schema as a context-free grammar and wrote the initial drafts of JSON Schema.



# Schema Authoring Guidance

This section is non-normative.



## Bundling multiple schemas into a single schema with $defs

It is possible to embed a schema into another schema, using "definitions".

## Loss of Precision

A large number of JSON parsers do not support arbitrary-precision decimals, but may round the number, or substitute it for positive or negative infinity.

If a JSON document is going to be used to encode numbers between machines that have these limitations, consider using the "minimum", "maximum", and "multipleOf" keywords to denote the interoperable subset of numbers.

If a JSON document is going to be used to encode large precision numbers, consider making a string version of the number available.

## Dereferencing URIs from multiple authorities

It is usually safe to assume that a single party wrote an entire JSON Schema document. Therefore, the schema may define schemas at any URI, but these definitions should only be usable within the context of that document, or other documents the same party has written. The definition of a schema at a particular URI should not "leak out" unless additional checking has been performed to verify the.

The easiest way to perform this checking is to use HTTP. If you download a schema from a particular authority, then it is reasonable to assume that any schema URIs for the same authority may be used everywhere. However, that server cannot define values for other authorities. For example, repo.example.com may define schemas for repo.example.com but not source.example.org.

## Refactoring "allOf", "anyOf", and "oneOf" {#refactoring}

Describe when it's possible to refactor keywords from inside aggregation keywords to outside the schema.


## Schema Sidecars

While JSON Schema can be used to describe many different aspects of a JSON document, it is not always desirable or practical to combine all of the things you want to describe into a single JSON Schema. For example, you my want to have the grammar/structure of the document in one schema, and localized versions of annotations in different files.

A sidecar is a pattern for writing schemas that add additional rules and annotations in a new file, but in terms of an existing schema. Some examples of using a sidecar:

* A party wants to translate the annotations to a different language without modifying the original schema.
* A party wants to create a "subclass" of a schema


This technique involves separating concerns of a JSON Schema into multiple schema URIs and documents along the authority lines and extension boundaries; splitting apart the schema into instances that are "open"/"extendable" and "closed"/"capped".

The most "open" and least restrictive aspects of the data model are defined first:

~~~json
{
  "$id": "http://example.com/class.json",
  "type": "object",
  "properties": {
    "name": { "type": "string" }
  },
  "$defs": [
    { "$anchor":"cap", "$ref": "#", "enumProperties": ["name"] }
  ]
}
~~~

Databases that are only able to store defined fields may use <`class.json#cap`> to validate the input; inputs with any unexpected properties will be rejected.

Meanwhile, "subclasses" of this schema may inherit from <`class.json`> while defining their own <`#cap`> definition.

~~~json
{
  "$id": "http://example.com/item.json",
  "$ref": "class.json",
  "properties": {
    "uuid": { "type": "string", "format": "uuid" }
  },
  "$defs": [
    { "$anchor":"cap", "$ref": "#", "enumProperties": ["name", "uuid"] }
  ]
}
~~~

Here is an interface that allows the generation of annotations from inputs that are known to be instances of the item:

~~~json
{
  "$id": "http://example.com/item.en.json",
  "$ref": "item.json",
  "properties": {
    "name": { "description": "A name for the product that will be shown as the primary label in search results." },
    "uuid": { "description": "A type 3 UUID" }
  }
}
~~~

# Implementor Guidance

This section is non-normative.

## Validation Interface

A validator will typically provide an interface that provides the following functionality:

* import a schema, given the JSON of the schema, and the URI it was found at;
* register user keywords and user formats;
* report schema errors, so that schema authoring problems may be identified and corrected;
* report any unrecognized keywords, formats, and references, so they may be imported; and
* use a schema to validate an input.

Validators should generally not inspect or dereference a URI, this is up to the application. If schemas are stored on the filesystem, network, or a database, it is generally up to the application to retrieve them and provide them to the validator, in a way that meets the needs of the application.

Validators may differ in when they verify the functionality of a schema for completeness. A validator may be entirely "static", and only consume input where the schema can guarantee a determinate result (accept/reject without exception). A validator may also be "dynamic", where unrecognized keywords and schema references are ignored for as long as possible in the hope the validation result may be useful, despite their presence.

Static validators may perform varying levels of optimization to maximize the number of schemas that can be imported, such as ignoring keywords that cannot affect the output, but would otherwise be unrecognized.



## Core Keywords are Context-Free

The required "core" keywords are selected for their reasonable memory and processing requirements. They are all "context-free", which means they can be parsed into a regular expression or context-free grammar that reads JSON as its input. This means it's possible to evaluate an input of any size within a fixed amount of memory per level of nesting.



## Multi-stage validation

JSON Schema has no access to information beyond the schema and input itself. JSON Schema validation doesn't, by itself, provide a mechanism to make acceptance on an external database or another document. However, it is still possible with annotations that describe the purpose of an instance, and to test if that purpose can be met. For example, you may describe a field as being the user ID in a particular database. With this, you could potentially verify that a user ID in an instance is described in this database.

Multi-stage validation is a technique for validating input against data beyond just the input itself.

Some "stages" of validation may go like:

0. Cardinality constraints (context-free grammar, interoperability constraints)
0. Context-sensitive constraints (e.g. closing tag name matches open tag name)
0. Full document consistency management (e.g. verify an ID exists elsewhere in the same document)
0. Application logic (e.g. business logic, basic computation)
0. External consistency validation (e.g. verify foreign keys and business logic)


## Environment sensitive variations of schemas

Some descriptions of schemas are behaviors that vary depending on the particular task being performed. In this sense, the keyword is encoding how to describe two schemas, one for each different use.

For example, the `readOnly` and `writeOnly` keywords only make sense within the context of a lifecycle of a resource and a protocol between a client and a server, managing that resource. Either the validator needs access to this environmental context, or, the keywords can be used to derive multiple environment-specific schemas, the appropriate one can be used depending on the situation.

TODO: Describe the function of the readOnly/writeOnly keywords.

# Reverse Compatibility Guidance

The following features were present in previous descriptions of JSON Schema, and this section describes how to implement these optional features, and/or to detect or work around the incompatibility. They may be normatively defined in a separate specification or future publication. Validators MAY implement these keywords in a manner to maximize reverse compatibility, and they are not expected to change if re-introduced, owing to use "in the wild". However the exact behavior is not defined formally.

The remainder of this section is non-normative.

Some previous drafts:

* https://www.ietf.org/archive/id/draft-zyp-json-schema-00.txt
* https://www.ietf.org/archive/id/draft-zyp-json-schema-01.txt
* https://www.ietf.org/archive/id/draft-zyp-json-schema-02.txt
* https://www.ietf.org/archive/id/draft-zyp-json-schema-03.txt


## Ignore unrecognized keywords

Previous releases of JSON Schema specified that unrecognized keywords must be ignored. While this is often a good rule-of-thumb in Internet protocols, it is generally paired with a mechanism to determine if the recipient understood or ignored the extension (e.g. by looking at the HTTP status code). The "indeterminate" result is the equivalent of using a status code to determine that a desired feature was ignored.

The previous behavior of accepting after ignoring unknown keywords is now called "indeterminate".



## Exclusive "$ref"

In early versions of JSON Schema, the "$ref" keyword turned the entire object into a JSON Reference object, and not read as a schema. This behavior was reworked due to large numbers of authors using "$ref" and keywords in the same schema object, expecting both to work.

It is of no benefit for authors to use $ref alongside properties that look like JSON Schema keywords with the _expectation_ they're going to be ignored; so typically no special consideration is needed.



## Annotation-only "format"

Various JSON Schema specifications have allowed the "format" keyword to be handled as an annotation keyword or an validation/assertion keyword.
Later releases allowed validation vs. annotation-only a configurable runtime option.
Yet again, the runtime option was made configurable by schema authors with a "$vocabulary" option, but this involves complexity of deploying a custom meta-schema, and there is no interoperable way to embed this configuration option inside the schema itself.
With the introduction of stronger interoperability requirements and the "indeterminate" evaluation result, these distinctions are no longer necessary.

It is not generally possible to detect when schema authors intended to use "format" only for annotation, but typically expressing an annotation also implies it will be parsed at some point, and so should be validated. If any violations have made it into databases because they weren't validated, this is usually unintentional.



## No decimal point in "integer" instances

In earlier versions of JSON Schema, `type: "integer"` restricted the syntax of integers to exclude decimal points, such that `1.0` was not an integer.

While JSON does not specifically prohibit this distinction, it's not clear this was intended, as JSON does not define separate productions for integers and decimals. Most implementations cannot distinguish between these two forms, including `JSON.parse` in ECMAScript itself, so this has never been interoperable behavior. Even the environments that did support this, it's good practice to define keywords to reject the narrowest possible set of inputs.

If strictly necessary, the "numberFormat" keyword is able to distinguish now numbers are notated.



## "id"

An alias for "$id".



## fragment in "$id"

"$id" and "id" keywords containing a fragment URI reference are now expressed using the "$anchor" keyword (e.g. `"$id": "#name"` becomes `"$anchor": "name"`) .



## "$schema"

The `$schema` keyword is used for several different purposes, most notably as a schema that annotates the keywords in a schema. It is also used to specify a "version" of JSON Schema, and as an extension mechanism for defining user-defined keywords.

The following values for this property are defined as standard:

* `http://json-schema.org/draft-03/schema#`
* `http://json-schema.org/draft-04/schema#`
* `http://json-schema.org/draft-06/schema#`
* `http://json-schema.org/draft-07/schema#`

If you implement all of the backwards compatibility features in this appendix, these cases may be ignored.

When seen with other values, it likely indicates that the schema is importing user-defined functionality. The current behavior of handling as an unrecognized keyword is sufficient to handle this case.



## "$vocabulary"

This keyword is an extension mechanism used within custom meta-schemas, to make them machine-readable, and usable in validators that otherwise would not be able to comprehend the meta-schema. It is exclusively used in these custom meta-schemas, and does not affect validation (it does not reject).


## "$dynamicRef" / "$dynamicAnchor"

TODO


## "uniqueItems"

This keyword is an assertion that rejects when any two array items are JSON-equivalent.

It is not a required keyword because it compares two items for equality, which requires potentially unbounded memory.

Further, it (seemingly) does not change the cardinality of the schema. In most cases, duplicate items should simply be ignored.


## Object item in "type"

Objects in "type" were used to describe schemas, as a simple alternative to using "anyOf".

Keywords of this form may be rewritten using "anyOf", replacing strings with the equivalent `{"type": ...}` schema. Additionally, most of the keywords can usually be factored out to the top level, removing the need for the "anyOf" keyword. See {{refactoring}} for information.

This was described through draft-zyp-json-schema-03.



## "extends"

Alias for "$ref".

This keyword permitted a variety of interpretations and was implemented inconsistently among implementations. As a result, this keyword is not broadly interoperable.



## "disallow"

Lists types of values that will cause a rejection.

Schemas of the form:

~~~json
{ "disallow": ["..."] }
~~~

Can generally be rewritten as:

~~~json
{ "not": { "type": ["..."] } }
~~~



## Boolean "required"

When `true`, this keyword specifies that the subschema must match at least one input, per object that the input is contained within.

Schemas of the form:

~~~json
{ "properties": { "foo": { "required": true } } }
~~~

Can generally be rewritten as:

~~~json
{ "required": [ "foo" ] }
~~~

This form was unusual in that it rejects without any input at all. It was changed to unify the processing model, so all keywords evaluate a concrete input, by describing the requirements in terms of "the object must contain these properties."



## Boolean "exclusiveMinimum" / "exclusiveMaximum"

If the keyword value is `true`, then ignore the corresponding "minimum" / "maximum" alias it to "exclusiveMinimum" / "exclusiveMaximum" instead.

Schemas of the form:

~~~json
{ "exclusiveMinimum": true, "minimum": 0 }
~~~

Can generally be rewritten as:

~~~json
{ "exclusiveMinimum": 0 }
~~~



### "dependencies"

Alias for "dependentRequired" and/or "dependentSchemas".



## "divisibleBy"

Alias for "multipleOf".



## "maxDecimal"

Used to encode the maximum number of decimal places a float may encode. This may be replaced by "multipleOf".

Schemas of the form:

~~~json
{ "maxDecimal": 2 }
~~~

Can generally be rewritten as:

~~~json
{ "multipleOf": 1e-2 }
~~~



## "unevaluatedItems" / "unevaluatedKeywords"

TODO



# Author's Discussion

This section contains considerations for making edits to the document before final publication.

RFC Editor: remove this section for publication as RFC.

## Foundational Model

JSON Schema is an _intersection_ based language, rather than a _union_ based language like most grammar languages. Combinations of rules refine the values accepted. While this makes it easier to describe a set of inputs that must meet multiple requirements, it is also more difficult to extend a schema and describe mutually exclusive combinations of values.

Being intersection based also makes it more complicated to specify and write a validator for. It is technically complicated to intersect multiple regular languages; it is not generally possible to intersect two context-free languages to a context-free language. Therefore care must be taken when specifying the mechanics of JSON Schema keywords.

## Scope

The scope of this document is somewhat reduced from the previous version of JSON Schema Core. It has been limited to describing essential functionality necessary for forward compatibility and interoperability within four critical uses (validation, annotation, hypermedia, and extensions).

## Terminology Changes

This document adopts some changes in terminology from previous drafts of JSON Schema Core, in order to align with other grammars, language descriptions, and schema languages:

* "apply": now "evaluate" as in "evaluate an input against a schema"
* "validate" is used more narrowly to mean "evaluate for acceptance" (implying the accept result is expected or desired)
* "valid"/"invalid": "validate" is now the process, "accept"/"reject" is the outcome
* "instance": now exclusively refers to JSON documents accepted by the schema; arbitrary JSON to be validated against some schema is now "input"
* "equality": The data model and equality functions are now merged into a single section, the JSON equivalence relation, which details which documents JSON Schema validators are supposed to treat as indistinguishable.

## Forward compatibility of annotations

Adding annotations should not impact the ability of validators to accept documents by causing an indeterminate result. It should be possible to add annotations to a schema that are ignored for validation purposes.

Note that even if you can add annotation-only keywords, these should still probably be put in a separate file; see "Sidecars" for more information.

## Support for reduced-value-space parsers

Many parsers will lose information that is within the equivalence relation. Typically, losing precision of decimal numbers.

In this case, the partitions of lost information shall equate together.

This means that if the two inputs reduce to the same parsed value, and one input accepts, and another rejects, then a validator working on the parsed value must accept.

## Schema Evolution

It's possible to write two schemas that are "equal" (that each describe the same set of JSON documents), but that permits different kinds of changes to be made to it. Depending on how a schema is written and which features it uses, it may be possible to extend some schemas with a desired functionality, but not others.

Notably, grammar languages typically include a way to extend rules. For example, in ABNF the `=/` operator expands the values that a rule will match. This is in contrast to JSON which normally only contracts a definition (by adding constraints).

## Inheritance

Inheritance is the quality when one schema can be configured to "inherit" various desirable qualities from another, such as a re-usable data structure. This often helps promote evolution. It is more accurate to think of this as an inference system, where the statement made by one instance implies another instance that makes the same statements (or some subset).

For the purposes of this heading, let's define a "class" as a schema that is used to assign a particular interpretation to an input known to be an instance of the class. (To disambiguate those polyglot documents that might be interpreted differently depending on the context.) When ð‘‹ is a subclass of ð‘Š, this means an instance of a subclass ð‘‹ also implies an instance of a base class ð‘Š, such that thereâ€™s a single function ð‘“: ð‘‹ â†’ ð‘Š where if ð‘¥ implies true things, so does ð‘¤ = ð‘“(ð‘¥).

This function is the casting function. It may be surjective and/or injective, which describes when and how you can derive instances "backwards" from the base class to the subclass. If the class inherits from a single base class, the whole subclass may be called "surjective" or "injective" as an abuse of notation.

Injective subclasses are "invertible": they have at most one inverse, and are usually strict subsets of the base class. For example, a base schema describes an interoperable Internet standard with numerous optional features, which not all implementations support. An implementation publishes a subclass describing the subset of values which it supports without error. By casting instances of the base class to instances of the subclass, the implementation knows that the instance is generally valid, and that the particular message is within the supported features.

Surjective subclasses can be cast to every possible instance of the base class. If the cast is not injective, there is multiple ways to invert the cast (create a subclass from the base class).

Subclasses may be neither injective nor surjective, which is more unusual, but just means not every instance of the base class has an associated subclass instance; but among those that do, there may be multiple subclass instances. Usually it is better to split these up into two classes, first an injective subclass, which itself has a surjective subclass that adapts the meaning.

Subclasses can also be both injective and surjective, also known as bijective or isomorphic. This is the case when the two classes are identical, except in their name. It may also be the case they use the same set of JSON values and possible meanings, but assign the meanings differently. (e.g. a set of status codes was renumbered.) Finally, it may be the case when the sets overlap (and are) but are otherwise the same size. (e.g. a property was renamed.)

Multiple inheritance and diamond types are also consistent in this scheme.

Related concepts are also seen in other areas, for example, a subproperty is when one property implies the existence of another.

### Schema-linked restrictions, for describing interoperability

Often a schema defines a common vocabulary for information exchange, but it contains optional features, or unbounded sizes (which is obviously unattainable). Further, different parties (servers) may have different resource limits that they want to describe in terms of the shared, common schema. The parties may want to define these limits for their own purposes. They may also like to share the schema to describe their particular resource limits to other parties on the network. For example, although a URL can technically be of unlimited length, most servers will reject URLs longer than 10k bytes.

Another example is for validators to describe which parts of JSON Schema they support. They may publish a meta-schema; the set of inputs represents the set of schemas they can use to evaluate input.

These types of schemas subclass the common, shared class. All instances of the subclass are known to work with the program, and are also automatically instances of the shared, base class, and compatible with the common protocol.

### Sidecars

A sidecar is a bijective (isomorphic) subclass, which produces optional annotations on top of a base schema. It may be used to  allow clients to select from among a variety of alternative annotations, such as different localizations of a file (e.g. English or Japanese).

Sidecars are essentially a subset of schema-linked restrictions which are also surjective (and therefore bijective) and only add annotations, not constraints. Additionally, they are generally optional and used at the option of a client. A server may publish multiple schemas, perhaps each one providing different localizations of a base schema. So you have a base schema, then annotations for the base in English, Japanese, etc.

The mechanics of this may cause some confusion: The sidecar is the subclass because the subclass can be created and linked to the base class without participation from the base class. Other than this, the features are, in some sense, backwards: you don't start with the subclass then derive the base class, but instead, sidecars are used when you have a base class, and you use the isomorphic property to work backwards and derive the subclass, which contains additional annotations (which are true, despite being defined after the base class was).

### Revision Management

When a schema is revised, you may want to express how some subset of the schema maps onto another schema. This is particularly useful when revising a schema to expand its functionality. For example, a property used to accept an integer, but a later revision of the property adds support for dates in string format.

There are several ways to approach this.

First, it's possible that the revision is a complete breakage, that there is no way to rewrite schema A into schema B; maybe a feature was removed. For those schemas that did not use the feature, the new version forms a subset of the functionality, and therefore is a "schema-linked restriction" subclass.

Second, the revision can add a feature that didn't exist before. This depends on if understanding the feature is mandatory or optional.

## Required core keywords

The core/required keywords are selected to be at least as expressive as a regular expression. Any regular grammar that can describe a subset of JSON, and meets the JSON equivalence relation (does not distinguish between equivalent JSON values), can also be described by JSON Schema.

If some application needs the same "container format" of JSON Schema but without any of the core keywords, this would require a new media type definition.

## What if a schema references other schemas on the network?

If you download an instance, it may come with an attached link relation pointing to the schema. However this is not necessarily a URL where you can download it; what if you need to provide a downloadable schema too? That is, how can you provide an alternate download URL if the schema you're referencing doesn't have one?

Then, what if that schema needs to reference another schema which has a separate download URL?

## Should unrecognized environment "$" keywords always error?

It's possible for some validators to ignore unrecognized keywords if they won't affect the validation result. For instance:

~~~json
{ "accept": { "halt": true } }
~~~

Despite including an unrecognized keyword, this schema will never reject (there is no definition for "halt" that could cause any input to reject). However some future keywords affect the output in unforeseen ways, and need to halt even in this situation. This might be indicated with the "$" prefix:

~~~json
{ "accept": { "$halt": true } }
~~~

## unrecognized argument properties

Suppose there is a property that does not validate/assert. e.g.

~~~json
{ "minContains": 4 }
~~~

Should this be regarded as an unrecognized keyword, only defined once the "contains" keyword is added? Or should it be ignored, and understood as an argument to "contains" from the beginning?

## Proposal: "someOf"

Alias for "anyOf." A pet peeve, as "any" suggests that no matches is still acceptable.

## Proposal: "equivalent alternatives"

An array of schemas that are supposed to do the same thing. If one schema is not understood, move onto the next one. e.g.

~~~json
{
  "equivalentOf": [
    {"$ref": "http://example.org/schema1.json"},
    {"$ref": "http://example.com/schema1.json"},
    {"$ref": "tag:2024,example.com/schema1.json"}
  ]
}
~~~

~~~json
{
  "equivalentOf": [
    {"format": "date"},
    {"pattern": "\\d{4}-\\d{2}-\\d{2}"}
  ]
}
~~~

## Proposal: Anchored regular expressions

Consider minting "patProperties" and "pat" which is anchored at the start and end, where

~~~json
{ "pat": "\\d{3}" }
~~~

Is an authoring convenience for:

~~~json
{ "pattern": "^\\d{3}$" }
~~~

## Proposal: "extendsObject"

This keyword would receive _all_ of the additionalProperties as a single object, to be evaluated.
This allows a schema to "intercept" certain properties by specifying them in "properties", then sending the remaining properties to "extendsObject".

base.schema:

~~~json
{
  "type": "object",
  "properties": {
    "name": { "type": "string" }
  },
  "additionalProperties": false
}
~~~

extensions.schema:

~~~json
{
  "type": "object",
  "properties": {
    "extension": {"type": "string"}
  },
  "extendsObject": {"$ref": "base.schema"}
}
~~~

instance:

~~~json
{
  "name": "foo",
  "extension": "bar"
}
~~~

In this case the "extension" property is accepted by "extensions.schema", then the remaining properties (`{"name": "foo"}`) are sent to "base.schema".

## Proposal: maxRecursion

In order to guarantee a memory upper bound even when recursion is in use, consider adding a "maxRecursion" keyword.

## Proposal: "concatString" / "repeatString" / "minRepeatString" / "maxRepeatString"

Keywords for context-free grammars in strings.


## Proposal: $extends / $constrains

Define a schema which is defined in terms of the constraints defined in another file. When it references using $extends, then any inputs that don't match the target are instead validated against the current schema.

$constrains is similar to $ref. Maybe it's even the same thing.

## Describe relationship to I-JSON

I-JSON (RFC 7493) is a subset of JSON that is widely interoperable, including with ECMAScript. E.g. it specifies numbers are 64 bit floats.
