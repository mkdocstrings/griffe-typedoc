# griffe\_typedoc

Griffe TypeDoc package.

Signatures for entire TypeScript programs using TypeDoc.

Classes:

- **`Accessor`** –

  A property accessor with getter and setter signatures.
- **`BlockTag`** –

  A comment tag and its content.
- **`BlockTagContent`** –

  A text, code, or inline tag segment in a comment.
- **`BlockTagContentKind`** –

  Kinds of content in a TypeDoc comment.
- **`BlockTagKind`** –

  Tags supported in TypeDoc comments.
- **`CallSignature`** –

  A callable signature with its parameters and return type.
- **`Class`** –

  A TypeScript class reflection.
- **`Comment`** –

  A TypeDoc comment with a summary and optional tags.
- **`Constructor`** –

  A constructor and its signatures.
- **`ConstructorSignature`** –

  A constructor signature with its parameters.
- **`Enum`** –

  A TypeScript enum reflection.
- **`EnumMember`** –

  A member of a TypeScript enum.
- **`FileRegistry`** –

  Source files and their associated reflections.
- **`Function`** –

  A TypeScript function and its call signatures.
- **`GetSignature`** –

  A getter signature.
- **`Group`** –

  A named group of reflections.
- **`IndexSignature`** –

  An index signature with its parameters and value type.
- **`Interface`** –

  A TypeScript interface reflection.
- **`LogLevel`** –

  Enumeration of available log levels.
- **`Method`** –

  A TypeScript method and its call signatures.
- **`Module`** –

  A TypeScript module reflection.
- **`Namespace`** –

  A TypeScript namespace reflection.
- **`Parameter`** –

  A parameter in a callable signature.
- **`Project`** –

  The root reflection of a TypeDoc project.
- **`Property`** –

  A TypeScript property reflection.
- **`Reference`** –

  A reflection that refers to another reflection by ID.
- **`Reflection`** –

  Base model for a TypeDoc reflection.
- **`ReflectionKind`** –

  Kinds of TypeDoc reflections.
- **`SetSignature`** –

  A setter signature with its parameters.
- **`Source`** –

  The source location of a reflection.
- **`Target`** –

  A reference target identified by its source file and qualified name.
- **`Type`** –

  A TypeScript type and the details associated with its kind.
- **`TypeAlias`** –

  A TypeScript type alias reflection.
- **`TypeKind`** –

  Kinds of TypeScript types represented by TypeDoc.
- **`TypeLiteral`** –

  A type literal with its members and signatures.
- **`TypeParameter`** –

  A generic type parameter with an optional constraint and default.
- **`TypedocDecoder`** –

  JSON decoder.
- **`Variable`** –

  A TypeScript variable reflection.

Functions:

- **`get_logger`** –

  Create and return a new logger instance.
- **`get_parser`** –

  Return the CLI argument parser.
- **`load`** –

  Load TypeScript API data using TypeDoc.
- **`main`** –

  Run the main program.
- **`patch_loggers`** –

  Patch loggers.

## Accessor

```
Accessor(
    *,
    id: int,
    name: str,
    variant: str,
    comment: Comment | None = None,
    children: list[Reflection] = list(),
    flags: dict = dict(),
    groups: list[Group] = list(),
    sources: list[Source] = list(),
    parent: Reflection | None = None,
    type: Type | None = None,
    get_signature: GetSignature | None = None,
    set_signature: SetSignature | None = None,
    overwrites: Type | None = None,
    implementation_of: Type | None = None,
    inherited_from: Type | None = None,
)
```

Bases: `Reflection`

A property accessor with getter and setter signatures.

Attributes:

- **`children`** (`list[Reflection]`) –

  Child reflections.
- **`comment`** (`Comment | None`) –

  Documentation comment associated with the reflection.
- **`final_target`** (`Reflection`) –

  Final reflection reached by following reference targets.
- **`flags`** (`dict`) –

  Reflection flags recorded by TypeDoc.
- **`get_signature`** (`GetSignature | None`) –

  Getter signature of the accessor.
- **`groups`** (`list[Group]`) –

  Named groups of child reflections.
- **`id`** (`int`) –

  Unique reflection ID within the project.
- **`implementation_of`** (`Type | None`) –

  Reference to the declaration that this reflection implements.
- **`inherited_from`** (`Type | None`) –

  Reference to the declaration that this reflection inherits.
- **`kind`** (`ReflectionKind`) –

  Kind of the reflection.
- **`name`** (`str`) –

  Name of the reflection.
- **`overwrites`** (`Type | None`) –

  Reference to the declaration that this reflection overrides.
- **`parent`** (`Reflection | None`) –

  Parent reflection, or `None` for a root reflection.
- **`path`** (`str`) –

  Slash-separated symbol path, with `index` modules omitted.
- **`resolved_groups`** (`list[Group]`) –

  Groups with child IDs replaced by their reflections.
- **`resolved_target`** (`Reflection`) –

  Referenced reflection resolved through the symbol map.
- **`root`** (`Reflection`) –

  The root ancestor of the reflection tree.
- **`root_module`** (`Reflection`) –

  The highest ancestor below the project, or this reflection if it has no parent.
- **`set_signature`** (`SetSignature | None`) –

  Setter signature of the accessor.
- **`source_contents`** (`str`) –

  Source lines joined together, with trailing whitespace and an opening brace removed.
- **`sources`** (`list[Source]`) –

  Source locations of the reflection.
- **`symbol_map`** (`dict[int, Reflection]`) –

  Reflections indexed by ID, inherited from the parent when available.
- **`type`** (`Type | None`) –

  Type associated with the reflection.
- **`variant`** (`str`) –

  Reflection variant recorded by TypeDoc.

### children

```
children: list[Reflection] = field(default_factory=list)
```

Child reflections.

### comment

```
comment: Comment | None = None
```

Documentation comment associated with the reflection.

### final\_target

```
final_target: Reflection
```

Final reflection reached by following reference targets.

### flags

```
flags: dict = field(default_factory=dict)
```

Reflection flags recorded by TypeDoc.

### get\_signature

```
get_signature: GetSignature | None = None
```

Getter signature of the accessor.

### groups

```
groups: list[Group] = field(default_factory=list)
```

Named groups of child reflections.

### id

```
id: int
```

Unique reflection ID within the project.

### implementation\_of

```
implementation_of: Type | None = None
```

Reference to the declaration that this reflection implements.

### inherited\_from

```
inherited_from: Type | None = None
```

Reference to the declaration that this reflection inherits.

### kind

```
kind: ReflectionKind
```

Kind of the reflection.

### name

```
name: str
```

Name of the reflection.

### overwrites

```
overwrites: Type | None = None
```

Reference to the declaration that this reflection overrides.

### parent

```
parent: Reflection | None = None
```

Parent reflection, or `None` for a root reflection.

### path

```
path: str
```

Slash-separated symbol path, with `index` modules omitted.

### resolved\_groups

```
resolved_groups: list[Group]
```

Groups with child IDs replaced by their reflections.

### resolved\_target

```
resolved_target: Reflection
```

Referenced reflection resolved through the symbol map.

### root

```
root: Reflection
```

The root ancestor of the reflection tree.

### root\_module

```
root_module: Reflection
```

The highest ancestor below the project, or this reflection if it has no parent.

### set\_signature

```
set_signature: SetSignature | None = None
```

Setter signature of the accessor.

### source\_contents

```
source_contents: str
```

Source lines joined together, with trailing whitespace and an opening brace removed.

### sources

```
sources: list[Source] = field(default_factory=list)
```

Source locations of the reflection.

### symbol\_map

```
symbol_map: dict[int, Reflection]
```

Reflections indexed by ID, inherited from the parent when available.

### type

```
type: Type | None = None
```

Type associated with the reflection.

### variant

```
variant: str
```

Reflection variant recorded by TypeDoc.

## BlockTag

```
BlockTag(
    *, kind: BlockTagKind, content: list[BlockTagContent]
)
```

A comment tag and its content.

Methods:

- **`markdown`** –

  Render tag content as Markdown.

Attributes:

- **`content`** (`list[BlockTagContent]`) –

  Content segments of the tag.
- **`kind`** (`BlockTagKind`) –

  Kind of comment tag.

### content

```
content: list[BlockTagContent]
```

Content segments of the tag.

### kind

```
kind: BlockTagKind
```

Kind of comment tag.

### markdown

```
markdown(**kwargs: Any) -> str
```

Render tag content as Markdown.

Parameters:

- #### **`**kwargs`**

  (`Any`, default: `{}` ) –

  Keyword arguments passed to each content segment's `markdown` method.

Returns:

- `str` –

  The rendered content segments joined together.

## BlockTagContent

```
BlockTagContent(
    *,
    kind: BlockTagContentKind,
    text: str,
    target: int | str | None = None,
    ts_link_text: str | None = None,
)
```

A text, code, or inline tag segment in a comment.

Methods:

- **`markdown`** –

  Render the content segment as Markdown.

Attributes:

- **`kind`** (`BlockTagContentKind`) –

  Kind of comment content.
- **`target`** (`int | str | None`) –

  Reflection ID or URL targeted by an inline link.
- **`text`** (`str`) –

  Text of the content segment.
- **`ts_link_text`** (`str | None`) –

  Link text supplied in the TypeScript comment.

### kind

```
kind: BlockTagContentKind
```

Kind of comment content.

### target

```
target: int | str | None = None
```

Reflection ID or URL targeted by an inline link.

### text

```
text: str
```

Text of the content segment.

### ts\_link\_text

```
ts_link_text: str | None = None
```

Link text supplied in the TypeScript comment.

### markdown

```
markdown(
    symbol_map: dict[int, Reflection] | None = None,
) -> str
```

Render the content segment as Markdown.

Parameters:

- #### **`symbol_map`**

  (`dict[int, Reflection] | None`, default: `None` ) –

  Reflections indexed by ID, used to resolve internal links.

Returns:

- `str` –

  Text, a Markdown link, or an autoref element for a resolved internal link.

## BlockTagContentKind

Bases: `Enum`

Kinds of content in a TypeDoc comment.

Attributes:

- **`CODE`** –

  Code content.
- **`INLINE_TAG`** –

  An inline comment tag.
- **`TEXT`** –

  Plain text content.

### CODE

```
CODE = 'code'
```

Code content.

### INLINE\_TAG

```
INLINE_TAG = 'inline-tag'
```

An inline comment tag.

### TEXT

```
TEXT = 'text'
```

Plain text content.

## BlockTagKind

Bases: `Enum`

Tags supported in TypeDoc comments.

Attributes:

- **`ALPHA`** –

  The `@alpha` comment tag.
- **`BETA`** –

  The `@beta` comment tag.
- **`CATEGORY`** –

  The `@category` comment tag.
- **`DEFAULT_VALUE`** –

  The `@defaultValue` comment tag.
- **`DEPRECATED`** –

  The `@deprecated` comment tag.
- **`ENUM`** –

  The `@enum` comment tag.
- **`EVENT`** –

  The `@event` comment tag.
- **`EVENT_PROPERTY`** –

  The `@eventProperty` comment tag.
- **`EXAMPLE`** –

  The `@example` comment tag.
- **`EXPERIMENTAL`** –

  The `@experimental` comment tag.
- **`GROUP`** –

  The `@group` comment tag.
- **`HIDDEN`** –

  The `@hidden` comment tag.
- **`IGNORE`** –

  The `@ignore` comment tag.
- **`INHERIT_DOC`** –

  The `@inheritDoc` comment tag.
- **`INTERFACE`** –

  The `@interface` comment tag.
- **`INTERNAL`** –

  The `@internal` comment tag.
- **`LABEL`** –

  The `@label` comment tag.
- **`LINK`** –

  The `@link` comment tag.
- **`MODULE`** –

  The `@module` comment tag.
- **`NAMESPACE`** –

  The `@namespace` comment tag.
- **`OVERLOAD`** –

  The `@overload` comment tag.
- **`OVERRIDE`** –

  The `@override` comment tag.
- **`PACKAGE_DOCUMENTATION`** –

  The `@packageDocumentation` comment tag.
- **`PARAM`** –

  The `@param` comment tag.
- **`PRIVATE`** –

  The `@private` comment tag.
- **`PRIVATE_REMARKS`** –

  The `@privateRemarks` comment tag.
- **`PROPERTY`** –

  The `@property` comment tag.
- **`PROTECTED`** –

  The `@protected` comment tag.
- **`PUBLIC`** –

  The `@public` comment tag.
- **`READONLY`** –

  The `@readonly` comment tag.
- **`REMARKS`** –

  The `@remarks` comment tag.
- **`RETURNS`** –

  The `@returns` comment tag.
- **`SATISFIES`** –

  The `@satisfies` comment tag.
- **`SEALED`** –

  The `@sealed` comment tag.
- **`SEE`** –

  The `@see` comment tag.
- **`TEMPLATE`** –

  The `@template` comment tag.
- **`THROWS`** –

  The `@throws` comment tag.
- **`TYPE_PARAM`** –

  The `@typeParam` comment tag.
- **`VIRTUAL`** –

  The `@virtual` comment tag.

### ALPHA

```
ALPHA = '@alpha'
```

The `@alpha` comment tag.

### BETA

```
BETA = '@beta'
```

The `@beta` comment tag.

### CATEGORY

```
CATEGORY = '@category'
```

The `@category` comment tag.

### DEFAULT\_VALUE

```
DEFAULT_VALUE = '@defaultValue'
```

The `@defaultValue` comment tag.

### DEPRECATED

```
DEPRECATED = '@deprecated'
```

The `@deprecated` comment tag.

### ENUM

```
ENUM = '@enum'
```

The `@enum` comment tag.

### EVENT

```
EVENT = '@event'
```

The `@event` comment tag.

### EVENT\_PROPERTY

```
EVENT_PROPERTY = '@eventProperty'
```

The `@eventProperty` comment tag.

### EXAMPLE

```
EXAMPLE = '@example'
```

The `@example` comment tag.

### EXPERIMENTAL

```
EXPERIMENTAL = '@experimental'
```

The `@experimental` comment tag.

### GROUP

```
GROUP = '@group'
```

The `@group` comment tag.

### HIDDEN

```
HIDDEN = '@hidden'
```

The `@hidden` comment tag.

### IGNORE

```
IGNORE = '@ignore'
```

The `@ignore` comment tag.

### INHERIT\_DOC

```
INHERIT_DOC = '@inheritDoc'
```

The `@inheritDoc` comment tag.

### INTERFACE

```
INTERFACE = '@interface'
```

The `@interface` comment tag.

### INTERNAL

```
INTERNAL = '@internal'
```

The `@internal` comment tag.

### LABEL

```
LABEL = '@label'
```

The `@label` comment tag.

### LINK

```
LINK = '@link'
```

The `@link` comment tag.

### MODULE

```
MODULE = '@module'
```

The `@module` comment tag.

### NAMESPACE

```
NAMESPACE = '@namespace'
```

The `@namespace` comment tag.

### OVERLOAD

```
OVERLOAD = '@overload'
```

The `@overload` comment tag.

### OVERRIDE

```
OVERRIDE = '@override'
```

The `@override` comment tag.

### PACKAGE\_DOCUMENTATION

```
PACKAGE_DOCUMENTATION = '@packageDocumentation'
```

The `@packageDocumentation` comment tag.

### PARAM

```
PARAM = '@param'
```

The `@param` comment tag.

### PRIVATE

```
PRIVATE = '@private'
```

The `@private` comment tag.

### PRIVATE\_REMARKS

```
PRIVATE_REMARKS = '@privateRemarks'
```

The `@privateRemarks` comment tag.

### PROPERTY

```
PROPERTY = '@property'
```

The `@property` comment tag.

### PROTECTED

```
PROTECTED = '@protected'
```

The `@protected` comment tag.

### PUBLIC

```
PUBLIC = '@public'
```

The `@public` comment tag.

### READONLY

```
READONLY = '@readonly'
```

The `@readonly` comment tag.

### REMARKS

```
REMARKS = '@remarks'
```

The `@remarks` comment tag.

### RETURNS

```
RETURNS = '@returns'
```

The `@returns` comment tag.

### SATISFIES

```
SATISFIES = '@satisfies'
```

The `@satisfies` comment tag.

### SEALED

```
SEALED = '@sealed'
```

The `@sealed` comment tag.

### SEE

```
SEE = '@see'
```

The `@see` comment tag.

### TEMPLATE

```
TEMPLATE = '@template'
```

The `@template` comment tag.

### THROWS

```
THROWS = '@throws'
```

The `@throws` comment tag.

### TYPE\_PARAM

```
TYPE_PARAM = '@typeParam'
```

The `@typeParam` comment tag.

### VIRTUAL

```
VIRTUAL = '@virtual'
```

The `@virtual` comment tag.

## CallSignature

```
CallSignature(
    *,
    id: int,
    name: str,
    variant: str,
    comment: Comment | None = None,
    children: list[Reflection] = list(),
    flags: dict = dict(),
    groups: list[Group] = list(),
    sources: list[Source] = list(),
    parent: Reflection | None = None,
    type: Type,
    parameters: list[Parameter] | None = None,
    type_parameters: list[TypeParameter] | None = None,
    overwrites: Type | None = None,
    implementation_of: Type | None = None,
    inherited_from: Type | None = None,
)
```

Bases: `Reflection`

A callable signature with its parameters and return type.

Attributes:

- **`children`** (`list[Reflection]`) –

  Child reflections.
- **`comment`** (`Comment | None`) –

  Documentation comment associated with the reflection.
- **`final_target`** (`Reflection`) –

  Final reflection reached by following reference targets.
- **`flags`** (`dict`) –

  Reflection flags recorded by TypeDoc.
- **`groups`** (`list[Group]`) –

  Named groups of child reflections.
- **`id`** (`int`) –

  Unique reflection ID within the project.
- **`implementation_of`** (`Type | None`) –

  Reference to the declaration that this reflection implements.
- **`inherited_from`** (`Type | None`) –

  Reference to the declaration that this reflection inherits.
- **`kind`** (`ReflectionKind`) –

  Kind of the reflection.
- **`name`** (`str`) –

  Name of the reflection.
- **`overwrites`** (`Type | None`) –

  Reference to the declaration that this reflection overrides.
- **`parameters`** (`list[Parameter] | None`) –

  Parameters of the signature.
- **`parent`** (`Reflection | None`) –

  Parent reflection, or `None` for a root reflection.
- **`path`** (`str`) –

  Slash-separated symbol path, with `index` modules omitted.
- **`resolved_groups`** (`list[Group]`) –

  Groups with child IDs replaced by their reflections.
- **`resolved_target`** (`Reflection`) –

  Referenced reflection resolved through the symbol map.
- **`root`** (`Reflection`) –

  The root ancestor of the reflection tree.
- **`root_module`** (`Reflection`) –

  The highest ancestor below the project, or this reflection if it has no parent.
- **`source_contents`** (`str`) –

  Source lines joined together, with trailing whitespace and an opening brace removed.
- **`sources`** (`list[Source]`) –

  Source locations of the reflection.
- **`symbol_map`** (`dict[int, Reflection]`) –

  Reflections indexed by ID, inherited from the parent when available.
- **`type`** (`Type`) –

  Return type of the signature.
- **`type_parameters`** (`list[TypeParameter] | None`) –

  Generic type parameters of the declaration.
- **`variant`** (`str`) –

  Reflection variant recorded by TypeDoc.

### children

```
children: list[Reflection] = field(default_factory=list)
```

Child reflections.

### comment

```
comment: Comment | None = None
```

Documentation comment associated with the reflection.

### final\_target

```
final_target: Reflection
```

Final reflection reached by following reference targets.

### flags

```
flags: dict = field(default_factory=dict)
```

Reflection flags recorded by TypeDoc.

### groups

```
groups: list[Group] = field(default_factory=list)
```

Named groups of child reflections.

### id

```
id: int
```

Unique reflection ID within the project.

### implementation\_of

```
implementation_of: Type | None = None
```

Reference to the declaration that this reflection implements.

### inherited\_from

```
inherited_from: Type | None = None
```

Reference to the declaration that this reflection inherits.

### kind

```
kind: ReflectionKind
```

Kind of the reflection.

### name

```
name: str
```

Name of the reflection.

### overwrites

```
overwrites: Type | None = None
```

Reference to the declaration that this reflection overrides.

### parameters

```
parameters: list[Parameter] | None = None
```

Parameters of the signature.

### parent

```
parent: Reflection | None = None
```

Parent reflection, or `None` for a root reflection.

### path

```
path: str
```

Slash-separated symbol path, with `index` modules omitted.

### resolved\_groups

```
resolved_groups: list[Group]
```

Groups with child IDs replaced by their reflections.

### resolved\_target

```
resolved_target: Reflection
```

Referenced reflection resolved through the symbol map.

### root

```
root: Reflection
```

The root ancestor of the reflection tree.

### root\_module

```
root_module: Reflection
```

The highest ancestor below the project, or this reflection if it has no parent.

### source\_contents

```
source_contents: str
```

Source lines joined together, with trailing whitespace and an opening brace removed.

### sources

```
sources: list[Source] = field(default_factory=list)
```

Source locations of the reflection.

### symbol\_map

```
symbol_map: dict[int, Reflection]
```

Reflections indexed by ID, inherited from the parent when available.

### type

```
type: Type
```

Return type of the signature.

### type\_parameters

```
type_parameters: list[TypeParameter] | None = None
```

Generic type parameters of the declaration.

### variant

```
variant: str
```

Reflection variant recorded by TypeDoc.

## Class

```
Class(
    *,
    id: int,
    name: str,
    variant: str,
    comment: Comment | None = None,
    children: list[Reflection] = list(),
    flags: dict = dict(),
    groups: list[Group] = list(),
    sources: list[Source] = list(),
    parent: Reflection | None = None,
    type: Type | None = None,
    extended_types: list[Type] | None = None,
    extended_by: list[Type] | None = None,
    implemented_types: list[Type] | None = None,
    index_signatures: list[IndexSignature] | None = None,
    type_parameters: list[TypeParameter] | None = None,
)
```

Bases: `Reflection`

A TypeScript class reflection.

Attributes:

- **`children`** (`list[Reflection]`) –

  Child reflections.
- **`comment`** (`Comment | None`) –

  Documentation comment associated with the reflection.
- **`extended_by`** (`list[Type] | None`) –

  Types that extend the declaration.
- **`extended_types`** (`list[Type] | None`) –

  Types extended by the declaration.
- **`final_target`** (`Reflection`) –

  Final reflection reached by following reference targets.
- **`flags`** (`dict`) –

  Reflection flags recorded by TypeDoc.
- **`groups`** (`list[Group]`) –

  Named groups of child reflections.
- **`id`** (`int`) –

  Unique reflection ID within the project.
- **`implemented_types`** (`list[Type] | None`) –

  Interfaces implemented by the class.
- **`index_signatures`** (`list[IndexSignature] | None`) –

  Index signatures of the declaration.
- **`kind`** (`ReflectionKind`) –

  Kind of the reflection.
- **`name`** (`str`) –

  Name of the reflection.
- **`parent`** (`Reflection | None`) –

  Parent reflection, or `None` for a root reflection.
- **`path`** (`str`) –

  Slash-separated symbol path, with `index` modules omitted.
- **`resolved_groups`** (`list[Group]`) –

  Groups with child IDs replaced by their reflections.
- **`resolved_target`** (`Reflection`) –

  Referenced reflection resolved through the symbol map.
- **`root`** (`Reflection`) –

  The root ancestor of the reflection tree.
- **`root_module`** (`Reflection`) –

  The highest ancestor below the project, or this reflection if it has no parent.
- **`source_contents`** (`str`) –

  Source lines joined together, with trailing whitespace and an opening brace removed.
- **`sources`** (`list[Source]`) –

  Source locations of the reflection.
- **`symbol_map`** (`dict[int, Reflection]`) –

  Reflections indexed by ID, inherited from the parent when available.
- **`type`** (`Type | None`) –

  Type associated with the reflection.
- **`type_parameters`** (`list[TypeParameter] | None`) –

  Generic type parameters of the declaration.
- **`variant`** (`str`) –

  Reflection variant recorded by TypeDoc.

### children

```
children: list[Reflection] = field(default_factory=list)
```

Child reflections.

### comment

```
comment: Comment | None = None
```

Documentation comment associated with the reflection.

### extended\_by

```
extended_by: list[Type] | None = None
```

Types that extend the declaration.

### extended\_types

```
extended_types: list[Type] | None = None
```

Types extended by the declaration.

### final\_target

```
final_target: Reflection
```

Final reflection reached by following reference targets.

### flags

```
flags: dict = field(default_factory=dict)
```

Reflection flags recorded by TypeDoc.

### groups

```
groups: list[Group] = field(default_factory=list)
```

Named groups of child reflections.

### id

```
id: int
```

Unique reflection ID within the project.

### implemented\_types

```
implemented_types: list[Type] | None = None
```

Interfaces implemented by the class.

### index\_signatures

```
index_signatures: list[IndexSignature] | None = None
```

Index signatures of the declaration.

### kind

```
kind: ReflectionKind
```

Kind of the reflection.

### name

```
name: str
```

Name of the reflection.

### parent

```
parent: Reflection | None = None
```

Parent reflection, or `None` for a root reflection.

### path

```
path: str
```

Slash-separated symbol path, with `index` modules omitted.

### resolved\_groups

```
resolved_groups: list[Group]
```

Groups with child IDs replaced by their reflections.

### resolved\_target

```
resolved_target: Reflection
```

Referenced reflection resolved through the symbol map.

### root

```
root: Reflection
```

The root ancestor of the reflection tree.

### root\_module

```
root_module: Reflection
```

The highest ancestor below the project, or this reflection if it has no parent.

### source\_contents

```
source_contents: str
```

Source lines joined together, with trailing whitespace and an opening brace removed.

### sources

```
sources: list[Source] = field(default_factory=list)
```

Source locations of the reflection.

### symbol\_map

```
symbol_map: dict[int, Reflection]
```

Reflections indexed by ID, inherited from the parent when available.

### type

```
type: Type | None = None
```

Type associated with the reflection.

### type\_parameters

```
type_parameters: list[TypeParameter] | None = None
```

Generic type parameters of the declaration.

### variant

```
variant: str
```

Reflection variant recorded by TypeDoc.

## Comment

```
Comment(
    *,
    summary: list[BlockTagContent],
    tags: list[BlockTag] | None = None,
    block_tags: list[BlockTag] | None = None,
)
```

A TypeDoc comment with a summary and optional tags.

Methods:

- **`markdown`** –

  Render the comment summary as Markdown.

Attributes:

- **`block_tags`** (`list[BlockTag] | None`) –

  Block tags associated with the comment.
- **`summary`** (`list[BlockTagContent]`) –

  Content segments of the comment summary.
- **`tags`** (`list[BlockTag] | None`) –

  Tags associated with the comment.

### block\_tags

```
block_tags: list[BlockTag] | None = None
```

Block tags associated with the comment.

### summary

```
summary: list[BlockTagContent]
```

Content segments of the comment summary.

### tags

```
tags: list[BlockTag] | None = None
```

Tags associated with the comment.

### markdown

```
markdown(**kwargs: Any) -> str
```

Render the comment summary as Markdown.

Parameters:

- #### **`**kwargs`**

  (`Any`, default: `{}` ) –

  Keyword arguments passed to each content segment's `markdown` method.

Returns:

- `str` –

  The rendered summary segments joined together.

## Constructor

```
Constructor(
    *,
    id: int,
    name: str,
    variant: str,
    comment: Comment | None = None,
    children: list[Reflection] = list(),
    flags: dict = dict(),
    groups: list[Group] = list(),
    sources: list[Source] = list(),
    parent: Reflection | None = None,
    type: Type | None = None,
    signatures: list[ConstructorSignature] | None = None,
    overwrites: Type | None = None,
    inherited_from: Type | None = None,
)
```

Bases: `Reflection`

A constructor and its signatures.

Attributes:

- **`children`** (`list[Reflection]`) –

  Child reflections.
- **`comment`** (`Comment | None`) –

  Documentation comment associated with the reflection.
- **`final_target`** (`Reflection`) –

  Final reflection reached by following reference targets.
- **`flags`** (`dict`) –

  Reflection flags recorded by TypeDoc.
- **`groups`** (`list[Group]`) –

  Named groups of child reflections.
- **`id`** (`int`) –

  Unique reflection ID within the project.
- **`inherited_from`** (`Type | None`) –

  Reference to the declaration that this reflection inherits.
- **`kind`** (`ReflectionKind`) –

  Kind of the reflection.
- **`name`** (`str`) –

  Name of the reflection.
- **`overwrites`** (`Type | None`) –

  Reference to the declaration that this reflection overrides.
- **`parent`** (`Reflection | None`) –

  Parent reflection, or `None` for a root reflection.
- **`path`** (`str`) –

  Slash-separated symbol path, with `index` modules omitted.
- **`resolved_groups`** (`list[Group]`) –

  Groups with child IDs replaced by their reflections.
- **`resolved_target`** (`Reflection`) –

  Referenced reflection resolved through the symbol map.
- **`root`** (`Reflection`) –

  The root ancestor of the reflection tree.
- **`root_module`** (`Reflection`) –

  The highest ancestor below the project, or this reflection if it has no parent.
- **`signatures`** (`list[ConstructorSignature] | None`) –

  Callable signatures of the reflection.
- **`source_contents`** (`str`) –

  Source lines joined together, with trailing whitespace and an opening brace removed.
- **`sources`** (`list[Source]`) –

  Source locations of the reflection.
- **`symbol_map`** (`dict[int, Reflection]`) –

  Reflections indexed by ID, inherited from the parent when available.
- **`type`** (`Type | None`) –

  Type associated with the reflection.
- **`variant`** (`str`) –

  Reflection variant recorded by TypeDoc.

### children

```
children: list[Reflection] = field(default_factory=list)
```

Child reflections.

### comment

```
comment: Comment | None = None
```

Documentation comment associated with the reflection.

### final\_target

```
final_target: Reflection
```

Final reflection reached by following reference targets.

### flags

```
flags: dict = field(default_factory=dict)
```

Reflection flags recorded by TypeDoc.

### groups

```
groups: list[Group] = field(default_factory=list)
```

Named groups of child reflections.

### id

```
id: int
```

Unique reflection ID within the project.

### inherited\_from

```
inherited_from: Type | None = None
```

Reference to the declaration that this reflection inherits.

### kind

```
kind: ReflectionKind
```

Kind of the reflection.

### name

```
name: str
```

Name of the reflection.

### overwrites

```
overwrites: Type | None = None
```

Reference to the declaration that this reflection overrides.

### parent

```
parent: Reflection | None = None
```

Parent reflection, or `None` for a root reflection.

### path

```
path: str
```

Slash-separated symbol path, with `index` modules omitted.

### resolved\_groups

```
resolved_groups: list[Group]
```

Groups with child IDs replaced by their reflections.

### resolved\_target

```
resolved_target: Reflection
```

Referenced reflection resolved through the symbol map.

### root

```
root: Reflection
```

The root ancestor of the reflection tree.

### root\_module

```
root_module: Reflection
```

The highest ancestor below the project, or this reflection if it has no parent.

### signatures

```
signatures: list[ConstructorSignature] | None = None
```

Callable signatures of the reflection.

### source\_contents

```
source_contents: str
```

Source lines joined together, with trailing whitespace and an opening brace removed.

### sources

```
sources: list[Source] = field(default_factory=list)
```

Source locations of the reflection.

### symbol\_map

```
symbol_map: dict[int, Reflection]
```

Reflections indexed by ID, inherited from the parent when available.

### type

```
type: Type | None = None
```

Type associated with the reflection.

### variant

```
variant: str
```

Reflection variant recorded by TypeDoc.

## ConstructorSignature

```
ConstructorSignature(
    *,
    id: int,
    name: str,
    variant: str,
    comment: Comment | None = None,
    children: list[Reflection] = list(),
    flags: dict = dict(),
    groups: list[Group] = list(),
    sources: list[Source] = list(),
    parent: Reflection | None = None,
    type: Type | None = None,
    parameters: list[Parameter] | None = None,
    overwrites: Type | None = None,
    inherited_from: Type | None = None,
    type_parameters: list[TypeParameter] | None = None,
)
```

Bases: `Reflection`

A constructor signature with its parameters.

Attributes:

- **`children`** (`list[Reflection]`) –

  Child reflections.
- **`comment`** (`Comment | None`) –

  Documentation comment associated with the reflection.
- **`final_target`** (`Reflection`) –

  Final reflection reached by following reference targets.
- **`flags`** (`dict`) –

  Reflection flags recorded by TypeDoc.
- **`groups`** (`list[Group]`) –

  Named groups of child reflections.
- **`id`** (`int`) –

  Unique reflection ID within the project.
- **`inherited_from`** (`Type | None`) –

  Reference to the declaration that this reflection inherits.
- **`kind`** (`ReflectionKind`) –

  Kind of the reflection.
- **`name`** (`str`) –

  Name of the reflection.
- **`overwrites`** (`Type | None`) –

  Reference to the declaration that this reflection overrides.
- **`parameters`** (`list[Parameter] | None`) –

  Parameters of the signature.
- **`parent`** (`Reflection | None`) –

  Parent reflection, or `None` for a root reflection.
- **`path`** (`str`) –

  Slash-separated symbol path, with `index` modules omitted.
- **`resolved_groups`** (`list[Group]`) –

  Groups with child IDs replaced by their reflections.
- **`resolved_target`** (`Reflection`) –

  Referenced reflection resolved through the symbol map.
- **`root`** (`Reflection`) –

  The root ancestor of the reflection tree.
- **`root_module`** (`Reflection`) –

  The highest ancestor below the project, or this reflection if it has no parent.
- **`source_contents`** (`str`) –

  Source lines joined together, with trailing whitespace and an opening brace removed.
- **`sources`** (`list[Source]`) –

  Source locations of the reflection.
- **`symbol_map`** (`dict[int, Reflection]`) –

  Reflections indexed by ID, inherited from the parent when available.
- **`type`** (`Type | None`) –

  Type associated with the reflection.
- **`type_parameters`** (`list[TypeParameter] | None`) –

  Generic type parameters of the declaration.
- **`variant`** (`str`) –

  Reflection variant recorded by TypeDoc.

### children

```
children: list[Reflection] = field(default_factory=list)
```

Child reflections.

### comment

```
comment: Comment | None = None
```

Documentation comment associated with the reflection.

### final\_target

```
final_target: Reflection
```

Final reflection reached by following reference targets.

### flags

```
flags: dict = field(default_factory=dict)
```

Reflection flags recorded by TypeDoc.

### groups

```
groups: list[Group] = field(default_factory=list)
```

Named groups of child reflections.

### id

```
id: int
```

Unique reflection ID within the project.

### inherited\_from

```
inherited_from: Type | None = None
```

Reference to the declaration that this reflection inherits.

### kind

```
kind: ReflectionKind
```

Kind of the reflection.

### name

```
name: str
```

Name of the reflection.

### overwrites

```
overwrites: Type | None = None
```

Reference to the declaration that this reflection overrides.

### parameters

```
parameters: list[Parameter] | None = None
```

Parameters of the signature.

### parent

```
parent: Reflection | None = None
```

Parent reflection, or `None` for a root reflection.

### path

```
path: str
```

Slash-separated symbol path, with `index` modules omitted.

### resolved\_groups

```
resolved_groups: list[Group]
```

Groups with child IDs replaced by their reflections.

### resolved\_target

```
resolved_target: Reflection
```

Referenced reflection resolved through the symbol map.

### root

```
root: Reflection
```

The root ancestor of the reflection tree.

### root\_module

```
root_module: Reflection
```

The highest ancestor below the project, or this reflection if it has no parent.

### source\_contents

```
source_contents: str
```

Source lines joined together, with trailing whitespace and an opening brace removed.

### sources

```
sources: list[Source] = field(default_factory=list)
```

Source locations of the reflection.

### symbol\_map

```
symbol_map: dict[int, Reflection]
```

Reflections indexed by ID, inherited from the parent when available.

### type

```
type: Type | None = None
```

Type associated with the reflection.

### type\_parameters

```
type_parameters: list[TypeParameter] | None = None
```

Generic type parameters of the declaration.

### variant

```
variant: str
```

Reflection variant recorded by TypeDoc.

## Enum

```
Enum(
    *,
    id: int,
    name: str,
    variant: str,
    comment: Comment | None = None,
    children: list[Reflection] = list(),
    flags: dict = dict(),
    groups: list[Group] = list(),
    sources: list[Source] = list(),
    parent: Reflection | None = None,
    type: Type | None = None,
)
```

Bases: `Reflection`

A TypeScript enum reflection.

Attributes:

- **`children`** (`list[Reflection]`) –

  Child reflections.
- **`comment`** (`Comment | None`) –

  Documentation comment associated with the reflection.
- **`final_target`** (`Reflection`) –

  Final reflection reached by following reference targets.
- **`flags`** (`dict`) –

  Reflection flags recorded by TypeDoc.
- **`groups`** (`list[Group]`) –

  Named groups of child reflections.
- **`id`** (`int`) –

  Unique reflection ID within the project.
- **`kind`** (`ReflectionKind`) –

  Kind of the reflection.
- **`name`** (`str`) –

  Name of the reflection.
- **`parent`** (`Reflection | None`) –

  Parent reflection, or `None` for a root reflection.
- **`path`** (`str`) –

  Slash-separated symbol path, with `index` modules omitted.
- **`resolved_groups`** (`list[Group]`) –

  Groups with child IDs replaced by their reflections.
- **`resolved_target`** (`Reflection`) –

  Referenced reflection resolved through the symbol map.
- **`root`** (`Reflection`) –

  The root ancestor of the reflection tree.
- **`root_module`** (`Reflection`) –

  The highest ancestor below the project, or this reflection if it has no parent.
- **`source_contents`** (`str`) –

  Source lines joined together, with trailing whitespace and an opening brace removed.
- **`sources`** (`list[Source]`) –

  Source locations of the reflection.
- **`symbol_map`** (`dict[int, Reflection]`) –

  Reflections indexed by ID, inherited from the parent when available.
- **`type`** (`Type | None`) –

  Type associated with the reflection.
- **`variant`** (`str`) –

  Reflection variant recorded by TypeDoc.

### children

```
children: list[Reflection] = field(default_factory=list)
```

Child reflections.

### comment

```
comment: Comment | None = None
```

Documentation comment associated with the reflection.

### final\_target

```
final_target: Reflection
```

Final reflection reached by following reference targets.

### flags

```
flags: dict = field(default_factory=dict)
```

Reflection flags recorded by TypeDoc.

### groups

```
groups: list[Group] = field(default_factory=list)
```

Named groups of child reflections.

### id

```
id: int
```

Unique reflection ID within the project.

### kind

```
kind: ReflectionKind
```

Kind of the reflection.

### name

```
name: str
```

Name of the reflection.

### parent

```
parent: Reflection | None = None
```

Parent reflection, or `None` for a root reflection.

### path

```
path: str
```

Slash-separated symbol path, with `index` modules omitted.

### resolved\_groups

```
resolved_groups: list[Group]
```

Groups with child IDs replaced by their reflections.

### resolved\_target

```
resolved_target: Reflection
```

Referenced reflection resolved through the symbol map.

### root

```
root: Reflection
```

The root ancestor of the reflection tree.

### root\_module

```
root_module: Reflection
```

The highest ancestor below the project, or this reflection if it has no parent.

### source\_contents

```
source_contents: str
```

Source lines joined together, with trailing whitespace and an opening brace removed.

### sources

```
sources: list[Source] = field(default_factory=list)
```

Source locations of the reflection.

### symbol\_map

```
symbol_map: dict[int, Reflection]
```

Reflections indexed by ID, inherited from the parent when available.

### type

```
type: Type | None = None
```

Type associated with the reflection.

### variant

```
variant: str
```

Reflection variant recorded by TypeDoc.

## EnumMember

```
EnumMember(
    *,
    id: int,
    name: str,
    variant: str,
    comment: Comment | None = None,
    children: list[Reflection] = list(),
    flags: dict = dict(),
    groups: list[Group] = list(),
    sources: list[Source] = list(),
    parent: Reflection | None = None,
    type: Type | None = None,
)
```

Bases: `Reflection`

A member of a TypeScript enum.

Attributes:

- **`children`** (`list[Reflection]`) –

  Child reflections.
- **`comment`** (`Comment | None`) –

  Documentation comment associated with the reflection.
- **`final_target`** (`Reflection`) –

  Final reflection reached by following reference targets.
- **`flags`** (`dict`) –

  Reflection flags recorded by TypeDoc.
- **`groups`** (`list[Group]`) –

  Named groups of child reflections.
- **`id`** (`int`) –

  Unique reflection ID within the project.
- **`kind`** (`ReflectionKind`) –

  Kind of the reflection.
- **`name`** (`str`) –

  Name of the reflection.
- **`parent`** (`Reflection | None`) –

  Parent reflection, or `None` for a root reflection.
- **`path`** (`str`) –

  Slash-separated symbol path, with `index` modules omitted.
- **`resolved_groups`** (`list[Group]`) –

  Groups with child IDs replaced by their reflections.
- **`resolved_target`** (`Reflection`) –

  Referenced reflection resolved through the symbol map.
- **`root`** (`Reflection`) –

  The root ancestor of the reflection tree.
- **`root_module`** (`Reflection`) –

  The highest ancestor below the project, or this reflection if it has no parent.
- **`source_contents`** (`str`) –

  Source lines joined together, with trailing whitespace and an opening brace removed.
- **`sources`** (`list[Source]`) –

  Source locations of the reflection.
- **`symbol_map`** (`dict[int, Reflection]`) –

  Reflections indexed by ID, inherited from the parent when available.
- **`type`** (`Type | None`) –

  Type associated with the reflection.
- **`variant`** (`str`) –

  Reflection variant recorded by TypeDoc.

### children

```
children: list[Reflection] = field(default_factory=list)
```

Child reflections.

### comment

```
comment: Comment | None = None
```

Documentation comment associated with the reflection.

### final\_target

```
final_target: Reflection
```

Final reflection reached by following reference targets.

### flags

```
flags: dict = field(default_factory=dict)
```

Reflection flags recorded by TypeDoc.

### groups

```
groups: list[Group] = field(default_factory=list)
```

Named groups of child reflections.

### id

```
id: int
```

Unique reflection ID within the project.

### kind

```
kind: ReflectionKind
```

Kind of the reflection.

### name

```
name: str
```

Name of the reflection.

### parent

```
parent: Reflection | None = None
```

Parent reflection, or `None` for a root reflection.

### path

```
path: str
```

Slash-separated symbol path, with `index` modules omitted.

### resolved\_groups

```
resolved_groups: list[Group]
```

Groups with child IDs replaced by their reflections.

### resolved\_target

```
resolved_target: Reflection
```

Referenced reflection resolved through the symbol map.

### root

```
root: Reflection
```

The root ancestor of the reflection tree.

### root\_module

```
root_module: Reflection
```

The highest ancestor below the project, or this reflection if it has no parent.

### source\_contents

```
source_contents: str
```

Source lines joined together, with trailing whitespace and an opening brace removed.

### sources

```
sources: list[Source] = field(default_factory=list)
```

Source locations of the reflection.

### symbol\_map

```
symbol_map: dict[int, Reflection]
```

Reflections indexed by ID, inherited from the parent when available.

### type

```
type: Type | None = None
```

Type associated with the reflection.

### variant

```
variant: str
```

Reflection variant recorded by TypeDoc.

## FileRegistry

```
FileRegistry(
    *, entries: dict[int, str], reflections: dict[int, int]
)
```

Source files and their associated reflections.

Methods:

- **`filepath`** –

  Return the file path associated with a reflection ID.

Attributes:

- **`entries`** (`dict[int, str]`) –

  File paths indexed by file ID.
- **`reflections`** (`dict[int, int]`) –

  Reflection IDs indexed by file ID.
- **`reverse_reflections`** (`dict[int, int]`) –

  File IDs indexed by reflection ID.

### entries

```
entries: dict[int, str]
```

File paths indexed by file ID.

### reflections

```
reflections: dict[int, int]
```

Reflection IDs indexed by file ID.

### reverse\_reflections

```
reverse_reflections: dict[int, int]
```

File IDs indexed by reflection ID.

### filepath

```
filepath(reflection_id: int) -> str
```

Return the file path associated with a reflection ID.

Parameters:

- #### **`reflection_id`**

  (`int`) –

  ID of the reflection whose file path is requested.

Returns:

- `str` –

  The registered file path.

Raises:

- `KeyError` –

  If the reflection or file ID is not registered.

## Function

```
Function(
    *,
    id: int,
    name: str,
    variant: str,
    comment: Comment | None = None,
    children: list[Reflection] = list(),
    flags: dict = dict(),
    groups: list[Group] = list(),
    sources: list[Source] = list(),
    parent: Reflection | None = None,
    type: Type | None = None,
    signatures: list[CallSignature],
)
```

Bases: `Reflection`

A TypeScript function and its call signatures.

Attributes:

- **`children`** (`list[Reflection]`) –

  Child reflections.
- **`comment`** (`Comment | None`) –

  Documentation comment associated with the reflection.
- **`exports`** (`list[Reflection]`) –

  References to properties of the first signature's return type declaration.
- **`final_target`** (`Reflection`) –

  Final reflection reached by following reference targets.
- **`flags`** (`dict`) –

  Reflection flags recorded by TypeDoc.
- **`groups`** (`list[Group]`) –

  Named groups of child reflections.
- **`id`** (`int`) –

  Unique reflection ID within the project.
- **`kind`** (`ReflectionKind`) –

  Kind of the reflection.
- **`name`** (`str`) –

  Name of the reflection.
- **`parent`** (`Reflection | None`) –

  Parent reflection, or `None` for a root reflection.
- **`path`** (`str`) –

  Slash-separated symbol path, with `index` modules omitted.
- **`resolved_groups`** (`list[Group]`) –

  Groups with child IDs replaced by their reflections.
- **`resolved_target`** (`Reflection`) –

  Referenced reflection resolved through the symbol map.
- **`root`** (`Reflection`) –

  The root ancestor of the reflection tree.
- **`root_module`** (`Reflection`) –

  The highest ancestor below the project, or this reflection if it has no parent.
- **`signatures`** (`list[CallSignature]`) –

  Callable signatures of the reflection.
- **`source_contents`** (`str`) –

  Source lines joined together, with trailing whitespace and an opening brace removed.
- **`sources`** (`list[Source]`) –

  Source locations of the reflection.
- **`symbol_map`** (`dict[int, Reflection]`) –

  Reflections indexed by ID, inherited from the parent when available.
- **`type`** (`Type | None`) –

  Type associated with the reflection.
- **`variant`** (`str`) –

  Reflection variant recorded by TypeDoc.

### children

```
children: list[Reflection] = field(default_factory=list)
```

Child reflections.

### comment

```
comment: Comment | None = None
```

Documentation comment associated with the reflection.

### exports

```
exports: list[Reflection]
```

References to properties of the first signature's return type declaration.

### final\_target

```
final_target: Reflection
```

Final reflection reached by following reference targets.

### flags

```
flags: dict = field(default_factory=dict)
```

Reflection flags recorded by TypeDoc.

### groups

```
groups: list[Group] = field(default_factory=list)
```

Named groups of child reflections.

### id

```
id: int
```

Unique reflection ID within the project.

### kind

```
kind: ReflectionKind
```

Kind of the reflection.

### name

```
name: str
```

Name of the reflection.

### parent

```
parent: Reflection | None = None
```

Parent reflection, or `None` for a root reflection.

### path

```
path: str
```

Slash-separated symbol path, with `index` modules omitted.

### resolved\_groups

```
resolved_groups: list[Group]
```

Groups with child IDs replaced by their reflections.

### resolved\_target

```
resolved_target: Reflection
```

Referenced reflection resolved through the symbol map.

### root

```
root: Reflection
```

The root ancestor of the reflection tree.

### root\_module

```
root_module: Reflection
```

The highest ancestor below the project, or this reflection if it has no parent.

### signatures

```
signatures: list[CallSignature]
```

Callable signatures of the reflection.

### source\_contents

```
source_contents: str
```

Source lines joined together, with trailing whitespace and an opening brace removed.

### sources

```
sources: list[Source] = field(default_factory=list)
```

Source locations of the reflection.

### symbol\_map

```
symbol_map: dict[int, Reflection]
```

Reflections indexed by ID, inherited from the parent when available.

### type

```
type: Type | None = None
```

Type associated with the reflection.

### variant

```
variant: str
```

Reflection variant recorded by TypeDoc.

## GetSignature

```
GetSignature(
    *,
    id: int,
    name: str,
    variant: str,
    comment: Comment | None = None,
    children: list[Reflection] = list(),
    flags: dict = dict(),
    groups: list[Group] = list(),
    sources: list[Source] = list(),
    parent: Reflection | None = None,
    type: Type | None = None,
    overwrites: Type | None = None,
    implementation_of: Type | None = None,
    inherited_from: Type | None = None,
)
```

Bases: `Reflection`

A getter signature.

Attributes:

- **`children`** (`list[Reflection]`) –

  Child reflections.
- **`comment`** (`Comment | None`) –

  Documentation comment associated with the reflection.
- **`final_target`** (`Reflection`) –

  Final reflection reached by following reference targets.
- **`flags`** (`dict`) –

  Reflection flags recorded by TypeDoc.
- **`groups`** (`list[Group]`) –

  Named groups of child reflections.
- **`id`** (`int`) –

  Unique reflection ID within the project.
- **`implementation_of`** (`Type | None`) –

  Reference to the declaration that this reflection implements.
- **`inherited_from`** (`Type | None`) –

  Reference to the declaration that this reflection inherits.
- **`kind`** (`ReflectionKind`) –

  Kind of the reflection.
- **`name`** (`str`) –

  Name of the reflection.
- **`overwrites`** (`Type | None`) –

  Reference to the declaration that this reflection overrides.
- **`parent`** (`Reflection | None`) –

  Parent reflection, or `None` for a root reflection.
- **`path`** (`str`) –

  Slash-separated symbol path, with `index` modules omitted.
- **`resolved_groups`** (`list[Group]`) –

  Groups with child IDs replaced by their reflections.
- **`resolved_target`** (`Reflection`) –

  Referenced reflection resolved through the symbol map.
- **`root`** (`Reflection`) –

  The root ancestor of the reflection tree.
- **`root_module`** (`Reflection`) –

  The highest ancestor below the project, or this reflection if it has no parent.
- **`source_contents`** (`str`) –

  Source lines joined together, with trailing whitespace and an opening brace removed.
- **`sources`** (`list[Source]`) –

  Source locations of the reflection.
- **`symbol_map`** (`dict[int, Reflection]`) –

  Reflections indexed by ID, inherited from the parent when available.
- **`type`** (`Type | None`) –

  Type associated with the reflection.
- **`variant`** (`str`) –

  Reflection variant recorded by TypeDoc.

### children

```
children: list[Reflection] = field(default_factory=list)
```

Child reflections.

### comment

```
comment: Comment | None = None
```

Documentation comment associated with the reflection.

### final\_target

```
final_target: Reflection
```

Final reflection reached by following reference targets.

### flags

```
flags: dict = field(default_factory=dict)
```

Reflection flags recorded by TypeDoc.

### groups

```
groups: list[Group] = field(default_factory=list)
```

Named groups of child reflections.

### id

```
id: int
```

Unique reflection ID within the project.

### implementation\_of

```
implementation_of: Type | None = None
```

Reference to the declaration that this reflection implements.

### inherited\_from

```
inherited_from: Type | None = None
```

Reference to the declaration that this reflection inherits.

### kind

```
kind: ReflectionKind
```

Kind of the reflection.

### name

```
name: str
```

Name of the reflection.

### overwrites

```
overwrites: Type | None = None
```

Reference to the declaration that this reflection overrides.

### parent

```
parent: Reflection | None = None
```

Parent reflection, or `None` for a root reflection.

### path

```
path: str
```

Slash-separated symbol path, with `index` modules omitted.

### resolved\_groups

```
resolved_groups: list[Group]
```

Groups with child IDs replaced by their reflections.

### resolved\_target

```
resolved_target: Reflection
```

Referenced reflection resolved through the symbol map.

### root

```
root: Reflection
```

The root ancestor of the reflection tree.

### root\_module

```
root_module: Reflection
```

The highest ancestor below the project, or this reflection if it has no parent.

### source\_contents

```
source_contents: str
```

Source lines joined together, with trailing whitespace and an opening brace removed.

### sources

```
sources: list[Source] = field(default_factory=list)
```

Source locations of the reflection.

### symbol\_map

```
symbol_map: dict[int, Reflection]
```

Reflections indexed by ID, inherited from the parent when available.

### type

```
type: Type | None = None
```

Type associated with the reflection.

### variant

```
variant: str
```

Reflection variant recorded by TypeDoc.

## Group

```
Group(*, title: str, children: list[int | Reflection])
```

A named group of reflections.

Attributes:

- **`children`** (`list[int | Reflection]`) –

  IDs or reflections belonging to the group.
- **`title`** (`str`) –

  Title of the group.

### children

```
children: list[int | Reflection]
```

IDs or reflections belonging to the group.

### title

```
title: str
```

Title of the group.

## IndexSignature

```
IndexSignature(
    *,
    id: int,
    name: str,
    variant: str,
    comment: Comment | None = None,
    children: list[Reflection] = list(),
    flags: dict = dict(),
    groups: list[Group] = list(),
    sources: list[Source] = list(),
    parent: Reflection | None = None,
    type: Type,
    parameters: list[Parameter] | None = None,
)
```

Bases: `Reflection`

An index signature with its parameters and value type.

Attributes:

- **`children`** (`list[Reflection]`) –

  Child reflections.
- **`comment`** (`Comment | None`) –

  Documentation comment associated with the reflection.
- **`final_target`** (`Reflection`) –

  Final reflection reached by following reference targets.
- **`flags`** (`dict`) –

  Reflection flags recorded by TypeDoc.
- **`groups`** (`list[Group]`) –

  Named groups of child reflections.
- **`id`** (`int`) –

  Unique reflection ID within the project.
- **`kind`** (`ReflectionKind`) –

  Kind of the reflection.
- **`name`** (`str`) –

  Name of the reflection.
- **`parameters`** (`list[Parameter] | None`) –

  Parameters of the signature.
- **`parent`** (`Reflection | None`) –

  Parent reflection, or `None` for a root reflection.
- **`path`** (`str`) –

  Slash-separated symbol path, with `index` modules omitted.
- **`resolved_groups`** (`list[Group]`) –

  Groups with child IDs replaced by their reflections.
- **`resolved_target`** (`Reflection`) –

  Referenced reflection resolved through the symbol map.
- **`root`** (`Reflection`) –

  The root ancestor of the reflection tree.
- **`root_module`** (`Reflection`) –

  The highest ancestor below the project, or this reflection if it has no parent.
- **`source_contents`** (`str`) –

  Source lines joined together, with trailing whitespace and an opening brace removed.
- **`sources`** (`list[Source]`) –

  Source locations of the reflection.
- **`symbol_map`** (`dict[int, Reflection]`) –

  Reflections indexed by ID, inherited from the parent when available.
- **`type`** (`Type`) –

  Value type of the index signature.
- **`variant`** (`str`) –

  Reflection variant recorded by TypeDoc.

### children

```
children: list[Reflection] = field(default_factory=list)
```

Child reflections.

### comment

```
comment: Comment | None = None
```

Documentation comment associated with the reflection.

### final\_target

```
final_target: Reflection
```

Final reflection reached by following reference targets.

### flags

```
flags: dict = field(default_factory=dict)
```

Reflection flags recorded by TypeDoc.

### groups

```
groups: list[Group] = field(default_factory=list)
```

Named groups of child reflections.

### id

```
id: int
```

Unique reflection ID within the project.

### kind

```
kind: ReflectionKind
```

Kind of the reflection.

### name

```
name: str
```

Name of the reflection.

### parameters

```
parameters: list[Parameter] | None = None
```

Parameters of the signature.

### parent

```
parent: Reflection | None = None
```

Parent reflection, or `None` for a root reflection.

### path

```
path: str
```

Slash-separated symbol path, with `index` modules omitted.

### resolved\_groups

```
resolved_groups: list[Group]
```

Groups with child IDs replaced by their reflections.

### resolved\_target

```
resolved_target: Reflection
```

Referenced reflection resolved through the symbol map.

### root

```
root: Reflection
```

The root ancestor of the reflection tree.

### root\_module

```
root_module: Reflection
```

The highest ancestor below the project, or this reflection if it has no parent.

### source\_contents

```
source_contents: str
```

Source lines joined together, with trailing whitespace and an opening brace removed.

### sources

```
sources: list[Source] = field(default_factory=list)
```

Source locations of the reflection.

### symbol\_map

```
symbol_map: dict[int, Reflection]
```

Reflections indexed by ID, inherited from the parent when available.

### type

```
type: Type
```

Value type of the index signature.

### variant

```
variant: str
```

Reflection variant recorded by TypeDoc.

## Interface

```
Interface(
    *,
    id: int,
    name: str,
    variant: str,
    comment: Comment | None = None,
    children: list[Reflection] = list(),
    flags: dict = dict(),
    groups: list[Group] = list(),
    sources: list[Source] = list(),
    parent: Reflection | None = None,
    type: Type | None = None,
    extended_types: list[Type] | None = None,
    extended_by: list[Type] | None = None,
    type_parameters: list[TypeParameter] | None = None,
    index_signature: IndexSignature | None = None,
    implemented_by: list[Type] | None = None,
    index_signatures: list[IndexSignature] | None = None,
    signatures: list[CallSignature] | None = None,
)
```

Bases: `Reflection`

A TypeScript interface reflection.

Attributes:

- **`children`** (`list[Reflection]`) –

  Child reflections.
- **`comment`** (`Comment | None`) –

  Documentation comment associated with the reflection.
- **`extended_by`** (`list[Type] | None`) –

  Types that extend the declaration.
- **`extended_types`** (`list[Type] | None`) –

  Types extended by the declaration.
- **`final_target`** (`Reflection`) –

  Final reflection reached by following reference targets.
- **`flags`** (`dict`) –

  Reflection flags recorded by TypeDoc.
- **`groups`** (`list[Group]`) –

  Named groups of child reflections.
- **`id`** (`int`) –

  Unique reflection ID within the project.
- **`implemented_by`** (`list[Type] | None`) –

  Types that implement the declaration.
- **`index_signature`** (`IndexSignature | None`) –

  Index signature of the interface.
- **`index_signatures`** (`list[IndexSignature] | None`) –

  Index signatures of the declaration.
- **`kind`** (`ReflectionKind`) –

  Kind of the reflection.
- **`name`** (`str`) –

  Name of the reflection.
- **`parent`** (`Reflection | None`) –

  Parent reflection, or `None` for a root reflection.
- **`path`** (`str`) –

  Slash-separated symbol path, with `index` modules omitted.
- **`resolved_groups`** (`list[Group]`) –

  Groups with child IDs replaced by their reflections.
- **`resolved_target`** (`Reflection`) –

  Referenced reflection resolved through the symbol map.
- **`root`** (`Reflection`) –

  The root ancestor of the reflection tree.
- **`root_module`** (`Reflection`) –

  The highest ancestor below the project, or this reflection if it has no parent.
- **`signatures`** (`list[CallSignature] | None`) –

  Callable signatures of the reflection.
- **`source_contents`** (`str`) –

  Source lines joined together, with trailing whitespace and an opening brace removed.
- **`sources`** (`list[Source]`) –

  Source locations of the reflection.
- **`symbol_map`** (`dict[int, Reflection]`) –

  Reflections indexed by ID, inherited from the parent when available.
- **`type`** (`Type | None`) –

  Type associated with the reflection.
- **`type_parameters`** (`list[TypeParameter] | None`) –

  Generic type parameters of the declaration.
- **`variant`** (`str`) –

  Reflection variant recorded by TypeDoc.

### children

```
children: list[Reflection] = field(default_factory=list)
```

Child reflections.

### comment

```
comment: Comment | None = None
```

Documentation comment associated with the reflection.

### extended\_by

```
extended_by: list[Type] | None = None
```

Types that extend the declaration.

### extended\_types

```
extended_types: list[Type] | None = None
```

Types extended by the declaration.

### final\_target

```
final_target: Reflection
```

Final reflection reached by following reference targets.

### flags

```
flags: dict = field(default_factory=dict)
```

Reflection flags recorded by TypeDoc.

### groups

```
groups: list[Group] = field(default_factory=list)
```

Named groups of child reflections.

### id

```
id: int
```

Unique reflection ID within the project.

### implemented\_by

```
implemented_by: list[Type] | None = None
```

Types that implement the declaration.

### index\_signature

```
index_signature: IndexSignature | None = None
```

Index signature of the interface.

### index\_signatures

```
index_signatures: list[IndexSignature] | None = None
```

Index signatures of the declaration.

### kind

```
kind: ReflectionKind
```

Kind of the reflection.

### name

```
name: str
```

Name of the reflection.

### parent

```
parent: Reflection | None = None
```

Parent reflection, or `None` for a root reflection.

### path

```
path: str
```

Slash-separated symbol path, with `index` modules omitted.

### resolved\_groups

```
resolved_groups: list[Group]
```

Groups with child IDs replaced by their reflections.

### resolved\_target

```
resolved_target: Reflection
```

Referenced reflection resolved through the symbol map.

### root

```
root: Reflection
```

The root ancestor of the reflection tree.

### root\_module

```
root_module: Reflection
```

The highest ancestor below the project, or this reflection if it has no parent.

### signatures

```
signatures: list[CallSignature] | None = None
```

Callable signatures of the reflection.

### source\_contents

```
source_contents: str
```

Source lines joined together, with trailing whitespace and an opening brace removed.

### sources

```
sources: list[Source] = field(default_factory=list)
```

Source locations of the reflection.

### symbol\_map

```
symbol_map: dict[int, Reflection]
```

Reflections indexed by ID, inherited from the parent when available.

### type

```
type: Type | None = None
```

Type associated with the reflection.

### type\_parameters

```
type_parameters: list[TypeParameter] | None = None
```

Generic type parameters of the declaration.

### variant

```
variant: str
```

Reflection variant recorded by TypeDoc.

## LogLevel

Bases: `Enum`

Enumeration of available log levels.

Attributes:

- **`critical`** –

  Critical error messages.
- **`debug`** –

  Debugging messages.
- **`error`** –

  Error messages.
- **`info`** –

  Informational messages.
- **`success`** –

  Messages reporting successful operations.
- **`trace`** –

  Detailed tracing messages.
- **`warning`** –

  Warning messages.

### critical

```
critical = 'critical'
```

Critical error messages.

### debug

```
debug = 'debug'
```

Debugging messages.

### error

```
error = 'error'
```

Error messages.

### info

```
info = 'info'
```

Informational messages.

### success

```
success = 'success'
```

Messages reporting successful operations.

### trace

```
trace = 'trace'
```

Detailed tracing messages.

### warning

```
warning = 'warning'
```

Warning messages.

## Method

```
Method(
    *,
    id: int,
    name: str,
    variant: str,
    comment: Comment | None = None,
    children: list[Reflection] = list(),
    flags: dict = dict(),
    groups: list[Group] = list(),
    sources: list[Source] = list(),
    parent: Reflection | None = None,
    type: Type | None = None,
    signatures: list[CallSignature],
    overwrites: Type | None = None,
    implementation_of: Type | None = None,
    inherited_from: Type | None = None,
)
```

Bases: `Reflection`

A TypeScript method and its call signatures.

Attributes:

- **`children`** (`list[Reflection]`) –

  Child reflections.
- **`comment`** (`Comment | None`) –

  Documentation comment associated with the reflection.
- **`final_target`** (`Reflection`) –

  Final reflection reached by following reference targets.
- **`flags`** (`dict`) –

  Reflection flags recorded by TypeDoc.
- **`groups`** (`list[Group]`) –

  Named groups of child reflections.
- **`id`** (`int`) –

  Unique reflection ID within the project.
- **`implementation_of`** (`Type | None`) –

  Reference to the declaration that this reflection implements.
- **`inherited_from`** (`Type | None`) –

  Reference to the declaration that this reflection inherits.
- **`kind`** (`ReflectionKind`) –

  Kind of the reflection.
- **`name`** (`str`) –

  Name of the reflection.
- **`overwrites`** (`Type | None`) –

  Reference to the declaration that this reflection overrides.
- **`parent`** (`Reflection | None`) –

  Parent reflection, or `None` for a root reflection.
- **`path`** (`str`) –

  Slash-separated symbol path, with `index` modules omitted.
- **`resolved_groups`** (`list[Group]`) –

  Groups with child IDs replaced by their reflections.
- **`resolved_target`** (`Reflection`) –

  Referenced reflection resolved through the symbol map.
- **`root`** (`Reflection`) –

  The root ancestor of the reflection tree.
- **`root_module`** (`Reflection`) –

  The highest ancestor below the project, or this reflection if it has no parent.
- **`signatures`** (`list[CallSignature]`) –

  Callable signatures of the reflection.
- **`source_contents`** (`str`) –

  Source lines joined together, with trailing whitespace and an opening brace removed.
- **`sources`** (`list[Source]`) –

  Source locations of the reflection.
- **`symbol_map`** (`dict[int, Reflection]`) –

  Reflections indexed by ID, inherited from the parent when available.
- **`type`** (`Type | None`) –

  Type associated with the reflection.
- **`variant`** (`str`) –

  Reflection variant recorded by TypeDoc.

### children

```
children: list[Reflection] = field(default_factory=list)
```

Child reflections.

### comment

```
comment: Comment | None = None
```

Documentation comment associated with the reflection.

### final\_target

```
final_target: Reflection
```

Final reflection reached by following reference targets.

### flags

```
flags: dict = field(default_factory=dict)
```

Reflection flags recorded by TypeDoc.

### groups

```
groups: list[Group] = field(default_factory=list)
```

Named groups of child reflections.

### id

```
id: int
```

Unique reflection ID within the project.

### implementation\_of

```
implementation_of: Type | None = None
```

Reference to the declaration that this reflection implements.

### inherited\_from

```
inherited_from: Type | None = None
```

Reference to the declaration that this reflection inherits.

### kind

```
kind: ReflectionKind
```

Kind of the reflection.

### name

```
name: str
```

Name of the reflection.

### overwrites

```
overwrites: Type | None = None
```

Reference to the declaration that this reflection overrides.

### parent

```
parent: Reflection | None = None
```

Parent reflection, or `None` for a root reflection.

### path

```
path: str
```

Slash-separated symbol path, with `index` modules omitted.

### resolved\_groups

```
resolved_groups: list[Group]
```

Groups with child IDs replaced by their reflections.

### resolved\_target

```
resolved_target: Reflection
```

Referenced reflection resolved through the symbol map.

### root

```
root: Reflection
```

The root ancestor of the reflection tree.

### root\_module

```
root_module: Reflection
```

The highest ancestor below the project, or this reflection if it has no parent.

### signatures

```
signatures: list[CallSignature]
```

Callable signatures of the reflection.

### source\_contents

```
source_contents: str
```

Source lines joined together, with trailing whitespace and an opening brace removed.

### sources

```
sources: list[Source] = field(default_factory=list)
```

Source locations of the reflection.

### symbol\_map

```
symbol_map: dict[int, Reflection]
```

Reflections indexed by ID, inherited from the parent when available.

### type

```
type: Type | None = None
```

Type associated with the reflection.

### variant

```
variant: str
```

Reflection variant recorded by TypeDoc.

## Module

```
Module(
    *,
    id: int,
    name: str,
    variant: str,
    comment: Comment | None = None,
    children: list[Reflection] = list(),
    flags: dict = dict(),
    groups: list[Group] = list(),
    sources: list[Source] = list(),
    parent: Reflection | None = None,
    type: Type | None = None,
    package_version: str | None = None,
    readme: str | None = None,
)
```

Bases: `Reflection`

A TypeScript module reflection.

Attributes:

- **`children`** (`list[Reflection]`) –

  Child reflections.
- **`comment`** (`Comment | None`) –

  Documentation comment associated with the reflection.
- **`exports`** (`list[Reflection]`) –

  Reflections exported by the module through an `export=` function, or an empty list.
- **`final_target`** (`Reflection`) –

  Final reflection reached by following reference targets.
- **`flags`** (`dict`) –

  Reflection flags recorded by TypeDoc.
- **`groups`** (`list[Group]`) –

  Named groups of child reflections.
- **`id`** (`int`) –

  Unique reflection ID within the project.
- **`kind`** (`ReflectionKind`) –

  Kind of the reflection.
- **`name`** (`str`) –

  Name of the reflection.
- **`package_version`** (`str | None`) –

  Version of the documented package.
- **`parent`** (`Reflection | None`) –

  Parent reflection, or `None` for a root reflection.
- **`path`** (`str`) –

  Slash-separated symbol path, with `index` modules omitted.
- **`readme`** (`str | None`) –

  README content associated with the reflection.
- **`resolved_groups`** (`list[Group]`) –

  Groups with child IDs replaced by their reflections.
- **`resolved_target`** (`Reflection`) –

  Referenced reflection resolved through the symbol map.
- **`root`** (`Reflection`) –

  The root ancestor of the reflection tree.
- **`root_module`** (`Reflection`) –

  The highest ancestor below the project, or this reflection if it has no parent.
- **`source_contents`** (`str`) –

  Source lines joined together, with trailing whitespace and an opening brace removed.
- **`sources`** (`list[Source]`) –

  Source locations of the reflection.
- **`symbol_map`** (`dict[int, Reflection]`) –

  Reflections indexed by ID, inherited from the parent when available.
- **`type`** (`Type | None`) –

  Type associated with the reflection.
- **`variant`** (`str`) –

  Reflection variant recorded by TypeDoc.

### children

```
children: list[Reflection] = field(default_factory=list)
```

Child reflections.

### comment

```
comment: Comment | None = None
```

Documentation comment associated with the reflection.

### exports

```
exports: list[Reflection]
```

Reflections exported by the module through an `export=` function, or an empty list.

### final\_target

```
final_target: Reflection
```

Final reflection reached by following reference targets.

### flags

```
flags: dict = field(default_factory=dict)
```

Reflection flags recorded by TypeDoc.

### groups

```
groups: list[Group] = field(default_factory=list)
```

Named groups of child reflections.

### id

```
id: int
```

Unique reflection ID within the project.

### kind

```
kind: ReflectionKind
```

Kind of the reflection.

### name

```
name: str
```

Name of the reflection.

### package\_version

```
package_version: str | None = None
```

Version of the documented package.

### parent

```
parent: Reflection | None = None
```

Parent reflection, or `None` for a root reflection.

### path

```
path: str
```

Slash-separated symbol path, with `index` modules omitted.

### readme

```
readme: str | None = None
```

README content associated with the reflection.

### resolved\_groups

```
resolved_groups: list[Group]
```

Groups with child IDs replaced by their reflections.

### resolved\_target

```
resolved_target: Reflection
```

Referenced reflection resolved through the symbol map.

### root

```
root: Reflection
```

The root ancestor of the reflection tree.

### root\_module

```
root_module: Reflection
```

The highest ancestor below the project, or this reflection if it has no parent.

### source\_contents

```
source_contents: str
```

Source lines joined together, with trailing whitespace and an opening brace removed.

### sources

```
sources: list[Source] = field(default_factory=list)
```

Source locations of the reflection.

### symbol\_map

```
symbol_map: dict[int, Reflection]
```

Reflections indexed by ID, inherited from the parent when available.

### type

```
type: Type | None = None
```

Type associated with the reflection.

### variant

```
variant: str
```

Reflection variant recorded by TypeDoc.

## Namespace

```
Namespace(
    *,
    id: int,
    name: str,
    variant: str,
    comment: Comment | None = None,
    children: list[Reflection] = list(),
    flags: dict = dict(),
    groups: list[Group] = list(),
    sources: list[Source] = list(),
    parent: Reflection | None = None,
    type: Type | None = None,
)
```

Bases: `Reflection`

A TypeScript namespace reflection.

Attributes:

- **`children`** (`list[Reflection]`) –

  Child reflections.
- **`comment`** (`Comment | None`) –

  Documentation comment associated with the reflection.
- **`final_target`** (`Reflection`) –

  Final reflection reached by following reference targets.
- **`flags`** (`dict`) –

  Reflection flags recorded by TypeDoc.
- **`groups`** (`list[Group]`) –

  Named groups of child reflections.
- **`id`** (`int`) –

  Unique reflection ID within the project.
- **`kind`** (`ReflectionKind`) –

  Kind of the reflection.
- **`name`** (`str`) –

  Name of the reflection.
- **`parent`** (`Reflection | None`) –

  Parent reflection, or `None` for a root reflection.
- **`path`** (`str`) –

  Slash-separated symbol path, with `index` modules omitted.
- **`resolved_groups`** (`list[Group]`) –

  Groups with child IDs replaced by their reflections.
- **`resolved_target`** (`Reflection`) –

  Referenced reflection resolved through the symbol map.
- **`root`** (`Reflection`) –

  The root ancestor of the reflection tree.
- **`root_module`** (`Reflection`) –

  The highest ancestor below the project, or this reflection if it has no parent.
- **`source_contents`** (`str`) –

  Source lines joined together, with trailing whitespace and an opening brace removed.
- **`sources`** (`list[Source]`) –

  Source locations of the reflection.
- **`symbol_map`** (`dict[int, Reflection]`) –

  Reflections indexed by ID, inherited from the parent when available.
- **`type`** (`Type | None`) –

  Type associated with the reflection.
- **`variant`** (`str`) –

  Reflection variant recorded by TypeDoc.

### children

```
children: list[Reflection] = field(default_factory=list)
```

Child reflections.

### comment

```
comment: Comment | None = None
```

Documentation comment associated with the reflection.

### final\_target

```
final_target: Reflection
```

Final reflection reached by following reference targets.

### flags

```
flags: dict = field(default_factory=dict)
```

Reflection flags recorded by TypeDoc.

### groups

```
groups: list[Group] = field(default_factory=list)
```

Named groups of child reflections.

### id

```
id: int
```

Unique reflection ID within the project.

### kind

```
kind: ReflectionKind
```

Kind of the reflection.

### name

```
name: str
```

Name of the reflection.

### parent

```
parent: Reflection | None = None
```

Parent reflection, or `None` for a root reflection.

### path

```
path: str
```

Slash-separated symbol path, with `index` modules omitted.

### resolved\_groups

```
resolved_groups: list[Group]
```

Groups with child IDs replaced by their reflections.

### resolved\_target

```
resolved_target: Reflection
```

Referenced reflection resolved through the symbol map.

### root

```
root: Reflection
```

The root ancestor of the reflection tree.

### root\_module

```
root_module: Reflection
```

The highest ancestor below the project, or this reflection if it has no parent.

### source\_contents

```
source_contents: str
```

Source lines joined together, with trailing whitespace and an opening brace removed.

### sources

```
sources: list[Source] = field(default_factory=list)
```

Source locations of the reflection.

### symbol\_map

```
symbol_map: dict[int, Reflection]
```

Reflections indexed by ID, inherited from the parent when available.

### type

```
type: Type | None = None
```

Type associated with the reflection.

### variant

```
variant: str
```

Reflection variant recorded by TypeDoc.

## Parameter

```
Parameter(
    *,
    id: int,
    name: str,
    variant: str,
    comment: Comment | None = None,
    children: list[Reflection] = list(),
    flags: dict = dict(),
    groups: list[Group] = list(),
    sources: list[Source] = list(),
    parent: Reflection | None = None,
    type: Type | None = None,
    default_value: str | None = None,
)
```

Bases: `Reflection`

A parameter in a callable signature.

Attributes:

- **`children`** (`list[Reflection]`) –

  Child reflections.
- **`comment`** (`Comment | None`) –

  Documentation comment associated with the reflection.
- **`default_value`** (`str | None`) –

  Default value as TypeScript source text.
- **`final_target`** (`Reflection`) –

  Final reflection reached by following reference targets.
- **`flags`** (`dict`) –

  Reflection flags recorded by TypeDoc.
- **`groups`** (`list[Group]`) –

  Named groups of child reflections.
- **`id`** (`int`) –

  Unique reflection ID within the project.
- **`kind`** (`ReflectionKind`) –

  Kind of the reflection.
- **`name`** (`str`) –

  Name of the reflection.
- **`parent`** (`Reflection | None`) –

  Parent reflection, or `None` for a root reflection.
- **`path`** (`str`) –

  Slash-separated symbol path, with `index` modules omitted.
- **`resolved_groups`** (`list[Group]`) –

  Groups with child IDs replaced by their reflections.
- **`resolved_target`** (`Reflection`) –

  Referenced reflection resolved through the symbol map.
- **`root`** (`Reflection`) –

  The root ancestor of the reflection tree.
- **`root_module`** (`Reflection`) –

  The highest ancestor below the project, or this reflection if it has no parent.
- **`source_contents`** (`str`) –

  Source lines joined together, with trailing whitespace and an opening brace removed.
- **`sources`** (`list[Source]`) –

  Source locations of the reflection.
- **`symbol_map`** (`dict[int, Reflection]`) –

  Reflections indexed by ID, inherited from the parent when available.
- **`type`** (`Type | None`) –

  Type of the parameter.
- **`variant`** (`str`) –

  Reflection variant recorded by TypeDoc.

### children

```
children: list[Reflection] = field(default_factory=list)
```

Child reflections.

### comment

```
comment: Comment | None = None
```

Documentation comment associated with the reflection.

### default\_value

```
default_value: str | None = None
```

Default value as TypeScript source text.

### final\_target

```
final_target: Reflection
```

Final reflection reached by following reference targets.

### flags

```
flags: dict = field(default_factory=dict)
```

Reflection flags recorded by TypeDoc.

### groups

```
groups: list[Group] = field(default_factory=list)
```

Named groups of child reflections.

### id

```
id: int
```

Unique reflection ID within the project.

### kind

```
kind: ReflectionKind
```

Kind of the reflection.

### name

```
name: str
```

Name of the reflection.

### parent

```
parent: Reflection | None = None
```

Parent reflection, or `None` for a root reflection.

### path

```
path: str
```

Slash-separated symbol path, with `index` modules omitted.

### resolved\_groups

```
resolved_groups: list[Group]
```

Groups with child IDs replaced by their reflections.

### resolved\_target

```
resolved_target: Reflection
```

Referenced reflection resolved through the symbol map.

### root

```
root: Reflection
```

The root ancestor of the reflection tree.

### root\_module

```
root_module: Reflection
```

The highest ancestor below the project, or this reflection if it has no parent.

### source\_contents

```
source_contents: str
```

Source lines joined together, with trailing whitespace and an opening brace removed.

### sources

```
sources: list[Source] = field(default_factory=list)
```

Source locations of the reflection.

### symbol\_map

```
symbol_map: dict[int, Reflection]
```

Reflections indexed by ID, inherited from the parent when available.

### type

```
type: Type | None = None
```

Type of the parameter.

### variant

```
variant: str
```

Reflection variant recorded by TypeDoc.

## Project

```
Project(
    *,
    id: int,
    name: str,
    variant: str,
    comment: Comment | None = None,
    children: list[Reflection] = list(),
    flags: dict = dict(),
    groups: list[Group] = list(),
    sources: list[Source] = list(),
    parent: Reflection | None = None,
    type: Type | None = None,
    package_name: str,
    readme: list[BlockTagContent] | None = None,
    symbol_id_map: dict[int, Reflection] = dict(),
    package_version: str | None = None,
    files: FileRegistry | None = None,
    schema_version: str | None = None,
)
```

Bases: `Reflection`

The root reflection of a TypeDoc project.

Attributes:

- **`children`** (`list[Reflection]`) –

  Child reflections.
- **`comment`** (`Comment | None`) –

  Documentation comment associated with the reflection.
- **`files`** (`FileRegistry | None`) –

  Registry of source files in the project.
- **`final_target`** (`Reflection`) –

  Final reflection reached by following reference targets.
- **`flags`** (`dict`) –

  Reflection flags recorded by TypeDoc.
- **`groups`** (`list[Group]`) –

  Named groups of child reflections.
- **`id`** (`int`) –

  Unique reflection ID within the project.
- **`kind`** (`ReflectionKind`) –

  Kind of the reflection.
- **`name`** (`str`) –

  Name of the reflection.
- **`package_name`** (`str`) –

  Name of the documented package.
- **`package_version`** (`str | None`) –

  Version of the documented package.
- **`parent`** (`Reflection | None`) –

  Parent reflection, or `None` for a root reflection.
- **`path`** (`str`) –

  Slash-separated symbol path, with `index` modules omitted.
- **`readme`** (`list[BlockTagContent] | None`) –

  README content associated with the reflection.
- **`resolved_groups`** (`list[Group]`) –

  Groups with child IDs replaced by their reflections.
- **`resolved_target`** (`Reflection`) –

  Referenced reflection resolved through the symbol map.
- **`root`** (`Reflection`) –

  The root ancestor of the reflection tree.
- **`root_module`** (`Reflection`) –

  The highest ancestor below the project, or this reflection if it has no parent.
- **`schema_version`** (`str | None`) –

  Version of the TypeDoc JSON schema, if included in the output.
- **`source_contents`** (`str`) –

  Source lines joined together, with trailing whitespace and an opening brace removed.
- **`sources`** (`list[Source]`) –

  Source locations of the reflection.
- **`symbol_id_map`** (`dict[int, Reflection]`) –

  Reflections indexed by ID.
- **`symbol_map`** (`dict[int, Reflection]`) –

  Project reflections indexed by ID.
- **`type`** (`Type | None`) –

  Type associated with the reflection.
- **`variant`** (`str`) –

  Reflection variant recorded by TypeDoc.

### children

```
children: list[Reflection] = field(default_factory=list)
```

Child reflections.

### comment

```
comment: Comment | None = None
```

Documentation comment associated with the reflection.

### files

```
files: FileRegistry | None = None
```

Registry of source files in the project.

### final\_target

```
final_target: Reflection
```

Final reflection reached by following reference targets.

### flags

```
flags: dict = field(default_factory=dict)
```

Reflection flags recorded by TypeDoc.

### groups

```
groups: list[Group] = field(default_factory=list)
```

Named groups of child reflections.

### id

```
id: int
```

Unique reflection ID within the project.

### kind

```
kind: ReflectionKind
```

Kind of the reflection.

### name

```
name: str
```

Name of the reflection.

### package\_name

```
package_name: str
```

Name of the documented package.

### package\_version

```
package_version: str | None = None
```

Version of the documented package.

### parent

```
parent: Reflection | None = None
```

Parent reflection, or `None` for a root reflection.

### path

```
path: str
```

Slash-separated symbol path, with `index` modules omitted.

### readme

```
readme: list[BlockTagContent] | None = None
```

README content associated with the reflection.

### resolved\_groups

```
resolved_groups: list[Group]
```

Groups with child IDs replaced by their reflections.

### resolved\_target

```
resolved_target: Reflection
```

Referenced reflection resolved through the symbol map.

### root

```
root: Reflection
```

The root ancestor of the reflection tree.

### root\_module

```
root_module: Reflection
```

The highest ancestor below the project, or this reflection if it has no parent.

### schema\_version

```
schema_version: str | None = None
```

Version of the TypeDoc JSON schema, if included in the output.

### source\_contents

```
source_contents: str
```

Source lines joined together, with trailing whitespace and an opening brace removed.

### sources

```
sources: list[Source] = field(default_factory=list)
```

Source locations of the reflection.

### symbol\_id\_map

```
symbol_id_map: dict[int, Reflection] = field(
    default_factory=dict, repr=False
)
```

Reflections indexed by ID.

### symbol\_map

```
symbol_map: dict[int, Reflection]
```

Project reflections indexed by ID.

### type

```
type: Type | None = None
```

Type associated with the reflection.

### variant

```
variant: str
```

Reflection variant recorded by TypeDoc.

## Property

```
Property(
    *,
    id: int,
    name: str,
    variant: str,
    comment: Comment | None = None,
    children: list[Reflection] = list(),
    flags: dict = dict(),
    groups: list[Group] = list(),
    sources: list[Source] = list(),
    parent: Reflection | None = None,
    type: Type,
    inherited_from: Type | None = None,
    overwrites: Type | None = None,
    default_value: str | None = None,
    implementation_of: Type | None = None,
)
```

Bases: `Reflection`

A TypeScript property reflection.

Attributes:

- **`children`** (`list[Reflection]`) –

  Child reflections.
- **`comment`** (`Comment | None`) –

  Documentation comment associated with the reflection.
- **`default_value`** (`str | None`) –

  Default value as TypeScript source text.
- **`final_target`** (`Reflection`) –

  Final reflection reached by following reference targets.
- **`flags`** (`dict`) –

  Reflection flags recorded by TypeDoc.
- **`groups`** (`list[Group]`) –

  Named groups of child reflections.
- **`id`** (`int`) –

  Unique reflection ID within the project.
- **`implementation_of`** (`Type | None`) –

  Reference to the declaration that this reflection implements.
- **`inherited_from`** (`Type | None`) –

  Reference to the declaration that this reflection inherits.
- **`kind`** (`ReflectionKind`) –

  Kind of the reflection.
- **`name`** (`str`) –

  Name of the reflection.
- **`overwrites`** (`Type | None`) –

  Reference to the declaration that this reflection overrides.
- **`parent`** (`Reflection | None`) –

  Parent reflection, or `None` for a root reflection.
- **`path`** (`str`) –

  Slash-separated symbol path, with `index` modules omitted.
- **`resolved_groups`** (`list[Group]`) –

  Groups with child IDs replaced by their reflections.
- **`resolved_target`** (`Reflection`) –

  Referenced reflection resolved through the symbol map.
- **`root`** (`Reflection`) –

  The root ancestor of the reflection tree.
- **`root_module`** (`Reflection`) –

  The highest ancestor below the project, or this reflection if it has no parent.
- **`source_contents`** (`str`) –

  Source lines joined together, with trailing whitespace and an opening brace removed.
- **`sources`** (`list[Source]`) –

  Source locations of the reflection.
- **`symbol_map`** (`dict[int, Reflection]`) –

  Reflections indexed by ID, inherited from the parent when available.
- **`type`** (`Type`) –

  Type of the property.
- **`variant`** (`str`) –

  Reflection variant recorded by TypeDoc.

### children

```
children: list[Reflection] = field(default_factory=list)
```

Child reflections.

### comment

```
comment: Comment | None = None
```

Documentation comment associated with the reflection.

### default\_value

```
default_value: str | None = None
```

Default value as TypeScript source text.

### final\_target

```
final_target: Reflection
```

Final reflection reached by following reference targets.

### flags

```
flags: dict = field(default_factory=dict)
```

Reflection flags recorded by TypeDoc.

### groups

```
groups: list[Group] = field(default_factory=list)
```

Named groups of child reflections.

### id

```
id: int
```

Unique reflection ID within the project.

### implementation\_of

```
implementation_of: Type | None = None
```

Reference to the declaration that this reflection implements.

### inherited\_from

```
inherited_from: Type | None = None
```

Reference to the declaration that this reflection inherits.

### kind

```
kind: ReflectionKind
```

Kind of the reflection.

### name

```
name: str
```

Name of the reflection.

### overwrites

```
overwrites: Type | None = None
```

Reference to the declaration that this reflection overrides.

### parent

```
parent: Reflection | None = None
```

Parent reflection, or `None` for a root reflection.

### path

```
path: str
```

Slash-separated symbol path, with `index` modules omitted.

### resolved\_groups

```
resolved_groups: list[Group]
```

Groups with child IDs replaced by their reflections.

### resolved\_target

```
resolved_target: Reflection
```

Referenced reflection resolved through the symbol map.

### root

```
root: Reflection
```

The root ancestor of the reflection tree.

### root\_module

```
root_module: Reflection
```

The highest ancestor below the project, or this reflection if it has no parent.

### source\_contents

```
source_contents: str
```

Source lines joined together, with trailing whitespace and an opening brace removed.

### sources

```
sources: list[Source] = field(default_factory=list)
```

Source locations of the reflection.

### symbol\_map

```
symbol_map: dict[int, Reflection]
```

Reflections indexed by ID, inherited from the parent when available.

### type

```
type: Type
```

Type of the property.

### variant

```
variant: str
```

Reflection variant recorded by TypeDoc.

## Reference

```
Reference(
    *,
    id: int,
    name: str,
    variant: str,
    comment: Comment | None = None,
    children: list[Reflection] = list(),
    flags: dict = dict(),
    groups: list[Group] = list(),
    sources: list[Source] = list(),
    parent: Reflection | None = None,
    type: Type | None = None,
    target: int,
)
```

Bases: `Reflection`

A reflection that refers to another reflection by ID.

Attributes:

- **`children`** (`list[Reflection]`) –

  Child reflections.
- **`comment`** (`Comment | None`) –

  Documentation comment associated with the reflection.
- **`final_target`** (`Reflection`) –

  Final reflection reached by following reference targets.
- **`flags`** (`dict`) –

  Reflection flags recorded by TypeDoc.
- **`groups`** (`list[Group]`) –

  Named groups of child reflections.
- **`id`** (`int`) –

  Unique reflection ID within the project.
- **`kind`** (`ReflectionKind`) –

  Kind of the reflection.
- **`name`** (`str`) –

  Name of the reflection.
- **`parent`** (`Reflection | None`) –

  Parent reflection, or `None` for a root reflection.
- **`path`** (`str`) –

  Slash-separated symbol path, with `index` modules omitted.
- **`resolved_groups`** (`list[Group]`) –

  Groups with child IDs replaced by their reflections.
- **`resolved_target`** (`Reflection`) –

  Referenced reflection resolved through the symbol map.
- **`root`** (`Reflection`) –

  The root ancestor of the reflection tree.
- **`root_module`** (`Reflection`) –

  The highest ancestor below the project, or this reflection if it has no parent.
- **`source_contents`** (`str`) –

  Source lines joined together, with trailing whitespace and an opening brace removed.
- **`sources`** (`list[Source]`) –

  Source locations of the reflection.
- **`symbol_map`** (`dict[int, Reflection]`) –

  Reflections indexed by ID, inherited from the parent when available.
- **`target`** (`int`) –

  ID of the referenced reflection.
- **`type`** (`Type | None`) –

  Type associated with the reflection.
- **`variant`** (`str`) –

  Reflection variant recorded by TypeDoc.

### children

```
children: list[Reflection] = field(default_factory=list)
```

Child reflections.

### comment

```
comment: Comment | None = None
```

Documentation comment associated with the reflection.

### final\_target

```
final_target: Reflection
```

Final reflection reached by following reference targets.

### flags

```
flags: dict = field(default_factory=dict)
```

Reflection flags recorded by TypeDoc.

### groups

```
groups: list[Group] = field(default_factory=list)
```

Named groups of child reflections.

### id

```
id: int
```

Unique reflection ID within the project.

### kind

```
kind: ReflectionKind
```

Kind of the reflection.

### name

```
name: str
```

Name of the reflection.

### parent

```
parent: Reflection | None = None
```

Parent reflection, or `None` for a root reflection.

### path

```
path: str
```

Slash-separated symbol path, with `index` modules omitted.

### resolved\_groups

```
resolved_groups: list[Group]
```

Groups with child IDs replaced by their reflections.

### resolved\_target

```
resolved_target: Reflection
```

Referenced reflection resolved through the symbol map.

### root

```
root: Reflection
```

The root ancestor of the reflection tree.

### root\_module

```
root_module: Reflection
```

The highest ancestor below the project, or this reflection if it has no parent.

### source\_contents

```
source_contents: str
```

Source lines joined together, with trailing whitespace and an opening brace removed.

### sources

```
sources: list[Source] = field(default_factory=list)
```

Source locations of the reflection.

### symbol\_map

```
symbol_map: dict[int, Reflection]
```

Reflections indexed by ID, inherited from the parent when available.

### target

```
target: int
```

ID of the referenced reflection.

### type

```
type: Type | None = None
```

Type associated with the reflection.

### variant

```
variant: str
```

Reflection variant recorded by TypeDoc.

## Reflection

```
Reflection(
    *,
    id: int,
    name: str,
    variant: str,
    comment: Comment | None = None,
    children: list[Reflection] = list(),
    flags: dict = dict(),
    groups: list[Group] = list(),
    sources: list[Source] = list(),
    parent: Reflection | None = None,
    type: Type | None = None,
)
```

Base model for a TypeDoc reflection.

Attributes:

- **`children`** (`list[Reflection]`) –

  Child reflections.
- **`comment`** (`Comment | None`) –

  Documentation comment associated with the reflection.
- **`final_target`** (`Reflection`) –

  Final reflection reached by following reference targets.
- **`flags`** (`dict`) –

  Reflection flags recorded by TypeDoc.
- **`groups`** (`list[Group]`) –

  Named groups of child reflections.
- **`id`** (`int`) –

  Unique reflection ID within the project.
- **`kind`** (`ReflectionKind`) –

  Kind of the reflection.
- **`name`** (`str`) –

  Name of the reflection.
- **`parent`** (`Reflection | None`) –

  Parent reflection, or `None` for a root reflection.
- **`path`** (`str`) –

  Slash-separated symbol path, with `index` modules omitted.
- **`resolved_groups`** (`list[Group]`) –

  Groups with child IDs replaced by their reflections.
- **`resolved_target`** (`Reflection`) –

  Referenced reflection resolved through the symbol map.
- **`root`** (`Reflection`) –

  The root ancestor of the reflection tree.
- **`root_module`** (`Reflection`) –

  The highest ancestor below the project, or this reflection if it has no parent.
- **`source_contents`** (`str`) –

  Source lines joined together, with trailing whitespace and an opening brace removed.
- **`sources`** (`list[Source]`) –

  Source locations of the reflection.
- **`symbol_map`** (`dict[int, Reflection]`) –

  Reflections indexed by ID, inherited from the parent when available.
- **`type`** (`Type | None`) –

  Type associated with the reflection.
- **`variant`** (`str`) –

  Reflection variant recorded by TypeDoc.

### children

```
children: list[Reflection] = field(default_factory=list)
```

Child reflections.

### comment

```
comment: Comment | None = None
```

Documentation comment associated with the reflection.

### final\_target

```
final_target: Reflection
```

Final reflection reached by following reference targets.

### flags

```
flags: dict = field(default_factory=dict)
```

Reflection flags recorded by TypeDoc.

### groups

```
groups: list[Group] = field(default_factory=list)
```

Named groups of child reflections.

### id

```
id: int
```

Unique reflection ID within the project.

### kind

```
kind: ReflectionKind
```

Kind of the reflection.

### name

```
name: str
```

Name of the reflection.

### parent

```
parent: Reflection | None = None
```

Parent reflection, or `None` for a root reflection.

### path

```
path: str
```

Slash-separated symbol path, with `index` modules omitted.

### resolved\_groups

```
resolved_groups: list[Group]
```

Groups with child IDs replaced by their reflections.

### resolved\_target

```
resolved_target: Reflection
```

Referenced reflection resolved through the symbol map.

### root

```
root: Reflection
```

The root ancestor of the reflection tree.

### root\_module

```
root_module: Reflection
```

The highest ancestor below the project, or this reflection if it has no parent.

### source\_contents

```
source_contents: str
```

Source lines joined together, with trailing whitespace and an opening brace removed.

### sources

```
sources: list[Source] = field(default_factory=list)
```

Source locations of the reflection.

### symbol\_map

```
symbol_map: dict[int, Reflection]
```

Reflections indexed by ID, inherited from the parent when available.

### type

```
type: Type | None = None
```

Type associated with the reflection.

### variant

```
variant: str
```

Reflection variant recorded by TypeDoc.

## ReflectionKind

Bases: `Enum`

Kinds of TypeDoc reflections.

Methods:

- **`from_int`** –

  Convert a TypeDoc reflection kind integer to an enum member.
- **`to_int`** –

  Return the TypeDoc integer identifying this reflection kind.

Attributes:

- **`ACCESSOR`** –

  The accessor reflection kind.
- **`CALL_SIGNATURE`** –

  The call signature reflection kind.
- **`CLASS`** –

  The class reflection kind.
- **`CONSTRUCTOR`** –

  The constructor reflection kind.
- **`CONSTRUCTOR_SIGNATURE`** –

  The constructor signature reflection kind.
- **`ENUM`** –

  The enum reflection kind.
- **`ENUM_MEMBER`** –

  The enum member reflection kind.
- **`FUNCTION`** –

  The function reflection kind.
- **`GET_SIGNATURE`** –

  The get signature reflection kind.
- **`INDEX_SIGNATURE`** –

  The index signature reflection kind.
- **`INTERFACE`** –

  The interface reflection kind.
- **`METHOD`** –

  The method reflection kind.
- **`MODULE`** –

  The module reflection kind.
- **`NAMESPACE`** –

  The namespace reflection kind.
- **`PARAMETER`** –

  The parameter reflection kind.
- **`PROJECT`** –

  The project reflection kind.
- **`PROPERTY`** –

  The property reflection kind.
- **`REFERENCE`** –

  The reference reflection kind.
- **`SET_SIGNATURE`** –

  The set signature reflection kind.
- **`TYPE_ALIAS`** –

  The type alias reflection kind.
- **`TYPE_LITERAL`** –

  The type literal reflection kind.
- **`TYPE_PARAMETER`** –

  The type parameter reflection kind.
- **`VARIABLE`** –

  The variable reflection kind.

### ACCESSOR

```
ACCESSOR = 'accessor'
```

The accessor reflection kind.

### CALL\_SIGNATURE

```
CALL_SIGNATURE = 'call_signature'
```

The call signature reflection kind.

### CLASS

```
CLASS = 'class'
```

The class reflection kind.

### CONSTRUCTOR

```
CONSTRUCTOR = 'constructor'
```

The constructor reflection kind.

### CONSTRUCTOR\_SIGNATURE

```
CONSTRUCTOR_SIGNATURE = 'constructor_signature'
```

The constructor signature reflection kind.

### ENUM

```
ENUM = 'enum'
```

The enum reflection kind.

### ENUM\_MEMBER

```
ENUM_MEMBER = 'enum_member'
```

The enum member reflection kind.

### FUNCTION

```
FUNCTION = 'function'
```

The function reflection kind.

### GET\_SIGNATURE

```
GET_SIGNATURE = 'get_signature'
```

The get signature reflection kind.

### INDEX\_SIGNATURE

```
INDEX_SIGNATURE = 'index_signature'
```

The index signature reflection kind.

### INTERFACE

```
INTERFACE = 'interface'
```

The interface reflection kind.

### METHOD

```
METHOD = 'method'
```

The method reflection kind.

### MODULE

```
MODULE = 'module'
```

The module reflection kind.

### NAMESPACE

```
NAMESPACE = 'namespace'
```

The namespace reflection kind.

### PARAMETER

```
PARAMETER = 'parameter'
```

The parameter reflection kind.

### PROJECT

```
PROJECT = 'project'
```

The project reflection kind.

### PROPERTY

```
PROPERTY = 'property'
```

The property reflection kind.

### REFERENCE

```
REFERENCE = 'reference'
```

The reference reflection kind.

### SET\_SIGNATURE

```
SET_SIGNATURE = 'set_signature'
```

The set signature reflection kind.

### TYPE\_ALIAS

```
TYPE_ALIAS = 'type_alias'
```

The type alias reflection kind.

### TYPE\_LITERAL

```
TYPE_LITERAL = 'type_literal'
```

The type literal reflection kind.

### TYPE\_PARAMETER

```
TYPE_PARAMETER = 'type_parameter'
```

The type parameter reflection kind.

### VARIABLE

```
VARIABLE = 'variable'
```

The variable reflection kind.

### from\_int

```
from_int(value: int) -> ReflectionKind
```

Convert a TypeDoc reflection kind integer to an enum member.

Parameters:

- #### **`value`**

  (`int`) –

  Integer identifying one reflection kind.

Returns:

- `ReflectionKind` –

  The matching reflection kind.

Raises:

- `KeyError` –

  If the integer does not identify a supported kind.

### to\_int

```
to_int() -> int
```

Return the TypeDoc integer identifying this reflection kind.

## SetSignature

```
SetSignature(
    *,
    id: int,
    name: str,
    variant: str,
    comment: Comment | None = None,
    children: list[Reflection] = list(),
    flags: dict = dict(),
    groups: list[Group] = list(),
    sources: list[Source] = list(),
    parent: Reflection | None = None,
    type: Type | None = None,
    parameters: list[Parameter] | None = None,
    overwrites: Type | None = None,
    implementation_of: Type | None = None,
    inherited_from: Type | None = None,
)
```

Bases: `Reflection`

A setter signature with its parameters.

Attributes:

- **`children`** (`list[Reflection]`) –

  Child reflections.
- **`comment`** (`Comment | None`) –

  Documentation comment associated with the reflection.
- **`final_target`** (`Reflection`) –

  Final reflection reached by following reference targets.
- **`flags`** (`dict`) –

  Reflection flags recorded by TypeDoc.
- **`groups`** (`list[Group]`) –

  Named groups of child reflections.
- **`id`** (`int`) –

  Unique reflection ID within the project.
- **`implementation_of`** (`Type | None`) –

  Reference to the declaration that this reflection implements.
- **`inherited_from`** (`Type | None`) –

  Reference to the declaration that this reflection inherits.
- **`kind`** (`ReflectionKind`) –

  Kind of the reflection.
- **`name`** (`str`) –

  Name of the reflection.
- **`overwrites`** (`Type | None`) –

  Reference to the declaration that this reflection overrides.
- **`parameters`** (`list[Parameter] | None`) –

  Parameters of the signature.
- **`parent`** (`Reflection | None`) –

  Parent reflection, or `None` for a root reflection.
- **`path`** (`str`) –

  Slash-separated symbol path, with `index` modules omitted.
- **`resolved_groups`** (`list[Group]`) –

  Groups with child IDs replaced by their reflections.
- **`resolved_target`** (`Reflection`) –

  Referenced reflection resolved through the symbol map.
- **`root`** (`Reflection`) –

  The root ancestor of the reflection tree.
- **`root_module`** (`Reflection`) –

  The highest ancestor below the project, or this reflection if it has no parent.
- **`source_contents`** (`str`) –

  Source lines joined together, with trailing whitespace and an opening brace removed.
- **`sources`** (`list[Source]`) –

  Source locations of the reflection.
- **`symbol_map`** (`dict[int, Reflection]`) –

  Reflections indexed by ID, inherited from the parent when available.
- **`type`** (`Type | None`) –

  Type associated with the reflection.
- **`variant`** (`str`) –

  Reflection variant recorded by TypeDoc.

### children

```
children: list[Reflection] = field(default_factory=list)
```

Child reflections.

### comment

```
comment: Comment | None = None
```

Documentation comment associated with the reflection.

### final\_target

```
final_target: Reflection
```

Final reflection reached by following reference targets.

### flags

```
flags: dict = field(default_factory=dict)
```

Reflection flags recorded by TypeDoc.

### groups

```
groups: list[Group] = field(default_factory=list)
```

Named groups of child reflections.

### id

```
id: int
```

Unique reflection ID within the project.

### implementation\_of

```
implementation_of: Type | None = None
```

Reference to the declaration that this reflection implements.

### inherited\_from

```
inherited_from: Type | None = None
```

Reference to the declaration that this reflection inherits.

### kind

```
kind: ReflectionKind
```

Kind of the reflection.

### name

```
name: str
```

Name of the reflection.

### overwrites

```
overwrites: Type | None = None
```

Reference to the declaration that this reflection overrides.

### parameters

```
parameters: list[Parameter] | None = None
```

Parameters of the signature.

### parent

```
parent: Reflection | None = None
```

Parent reflection, or `None` for a root reflection.

### path

```
path: str
```

Slash-separated symbol path, with `index` modules omitted.

### resolved\_groups

```
resolved_groups: list[Group]
```

Groups with child IDs replaced by their reflections.

### resolved\_target

```
resolved_target: Reflection
```

Referenced reflection resolved through the symbol map.

### root

```
root: Reflection
```

The root ancestor of the reflection tree.

### root\_module

```
root_module: Reflection
```

The highest ancestor below the project, or this reflection if it has no parent.

### source\_contents

```
source_contents: str
```

Source lines joined together, with trailing whitespace and an opening brace removed.

### sources

```
sources: list[Source] = field(default_factory=list)
```

Source locations of the reflection.

### symbol\_map

```
symbol_map: dict[int, Reflection]
```

Reflections indexed by ID, inherited from the parent when available.

### type

```
type: Type | None = None
```

Type associated with the reflection.

### variant

```
variant: str
```

Reflection variant recorded by TypeDoc.

## Source

```
Source(
    *,
    file_name: str,
    line: int,
    character: int,
    url: str | None = None,
)
```

The source location of a reflection.

Attributes:

- **`character`** (`int`) –

  Character offset within the source line.
- **`contents`** (`str`) –

  Source text at the recorded line number, including its line ending.
- **`file_name`** (`str`) –

  Name of the source file.
- **`filepath`** (`str`) –

  Path of the source file resolved through the project file registry.
- **`line`** (`int`) –

  Source line number, starting at one.
- **`url`** (`str | None`) –

  URL of the source location.

### character

```
character: int
```

Character offset within the source line.

### contents

```
contents: str
```

Source text at the recorded line number, including its line ending.

### file\_name

```
file_name: str
```

Name of the source file.

### filepath

```
filepath: str
```

Path of the source file resolved through the project file registry.

### line

```
line: int
```

Source line number, starting at one.

### url

```
url: str | None = None
```

URL of the source location.

## Target

```
Target(*, source_file_name: str, qualified_name: str)
```

A reference target identified by its source file and qualified name.

Attributes:

- **`qualified_name`** (`str`) –

  Qualified name of the referenced symbol.
- **`source_file_name`** (`str`) –

  Source file containing the target.

### qualified\_name

```
qualified_name: str
```

Qualified name of the referenced symbol.

### source\_file\_name

```
source_file_name: str
```

Source file containing the target.

## Type

```
Type(
    *,
    type: TypeKind,
    name: str | None = None,
    target: int | Target | None = None,
    package: str | None = None,
    type_arguments: list[Type] | None = None,
    qualified_name: str | None = None,
    element_type: Type | None = None,
    refers_to_type_parameter: bool | None = None,
    value: str | None = None,
    types: list[Type] | None = None,
    declaration: TypeLiteral | None = None,
    elements: list[Type] | None = None,
    prefer_values: bool | None = None,
    query_type: Type | None = None,
    operator: str | None = None,
    parameter: str | None = None,
    parameter_type: Type | None = None,
    template_type: Type | None = None,
)
```

A TypeScript type and the details associated with its kind.

Attributes:

- **`declaration`** (`TypeLiteral | None`) –

  Declaration of a reflection type.
- **`element_type`** (`Type | None`) –

  Element type of an array.
- **`elements`** (`list[Type] | None`) –

  Element types of a tuple.
- **`name`** (`str | None`) –

  Name of the type, when applicable.
- **`operator`** (`str | None`) –

  Operator applied to a type.
- **`package`** (`str | None`) –

  Package containing the referenced type.
- **`parameter`** (`str | None`) –

  Parameter name in a mapped type.
- **`parameter_type`** (`Type | None`) –

  Type of the parameter in a mapped type.
- **`prefer_values`** (`bool | None`) –

  Whether the type reference prefers a value target.
- **`qualified_name`** (`str | None`) –

  Qualified name of the referenced symbol.
- **`query_type`** (`Type | None`) –

  Type referenced by a type query.
- **`refers_to_type_parameter`** (`bool | None`) –

  Whether the reference points to a type parameter.
- **`target`** (`int | Target | None`) –

  Reflection ID or external symbol targeted by a reference type.
- **`template_type`** (`Type | None`) –

  Template type used by a mapped type.
- **`type`** (`TypeKind`) –

  Kind of the TypeScript type.
- **`type_arguments`** (`list[Type] | None`) –

  Type arguments supplied to a generic type.
- **`types`** (`list[Type] | None`) –

  Types in a union or intersection.
- **`value`** (`str | None`) –

  Value of a literal type.

### declaration

```
declaration: TypeLiteral | None = None
```

Declaration of a reflection type.

### element\_type

```
element_type: Type | None = None
```

Element type of an array.

### elements

```
elements: list[Type] | None = None
```

Element types of a tuple.

### name

```
name: str | None = None
```

Name of the type, when applicable.

### operator

```
operator: str | None = None
```

Operator applied to a type.

### package

```
package: str | None = None
```

Package containing the referenced type.

### parameter

```
parameter: str | None = None
```

Parameter name in a mapped type.

### parameter\_type

```
parameter_type: Type | None = None
```

Type of the parameter in a mapped type.

### prefer\_values

```
prefer_values: bool | None = None
```

Whether the type reference prefers a value target.

### qualified\_name

```
qualified_name: str | None = None
```

Qualified name of the referenced symbol.

### query\_type

```
query_type: Type | None = None
```

Type referenced by a type query.

### refers\_to\_type\_parameter

```
refers_to_type_parameter: bool | None = None
```

Whether the reference points to a type parameter.

### target

```
target: int | Target | None = None
```

Reflection ID or external symbol targeted by a reference type.

### template\_type

```
template_type: Type | None = None
```

Template type used by a mapped type.

### type

```
type: TypeKind
```

Kind of the TypeScript type.

### type\_arguments

```
type_arguments: list[Type] | None = None
```

Type arguments supplied to a generic type.

### types

```
types: list[Type] | None = None
```

Types in a union or intersection.

### value

```
value: str | None = None
```

Value of a literal type.

## TypeAlias

```
TypeAlias(
    *,
    id: int,
    name: str,
    variant: str,
    comment: Comment | None = None,
    children: list[Reflection] = list(),
    flags: dict = dict(),
    groups: list[Group] = list(),
    sources: list[Source] = list(),
    parent: Reflection | None = None,
    type: Type,
    type_parameters: list[TypeParameter] | None = None,
    implemented_by: list[Type] | None = None,
)
```

Bases: `Reflection`

A TypeScript type alias reflection.

Attributes:

- **`children`** (`list[Reflection]`) –

  Child reflections.
- **`comment`** (`Comment | None`) –

  Documentation comment associated with the reflection.
- **`final_target`** (`Reflection`) –

  Final reflection reached by following reference targets.
- **`flags`** (`dict`) –

  Reflection flags recorded by TypeDoc.
- **`groups`** (`list[Group]`) –

  Named groups of child reflections.
- **`id`** (`int`) –

  Unique reflection ID within the project.
- **`implemented_by`** (`list[Type] | None`) –

  Types that implement the declaration.
- **`kind`** (`ReflectionKind`) –

  Kind of the reflection.
- **`name`** (`str`) –

  Name of the reflection.
- **`parent`** (`Reflection | None`) –

  Parent reflection, or `None` for a root reflection.
- **`path`** (`str`) –

  Slash-separated symbol path, with `index` modules omitted.
- **`resolved_groups`** (`list[Group]`) –

  Groups with child IDs replaced by their reflections.
- **`resolved_target`** (`Reflection`) –

  Referenced reflection resolved through the symbol map.
- **`root`** (`Reflection`) –

  The root ancestor of the reflection tree.
- **`root_module`** (`Reflection`) –

  The highest ancestor below the project, or this reflection if it has no parent.
- **`source_contents`** (`str`) –

  Source lines joined together, with trailing whitespace and an opening brace removed.
- **`sources`** (`list[Source]`) –

  Source locations of the reflection.
- **`symbol_map`** (`dict[int, Reflection]`) –

  Reflections indexed by ID, inherited from the parent when available.
- **`type`** (`Type`) –

  Type represented by the alias.
- **`type_parameters`** (`list[TypeParameter] | None`) –

  Generic type parameters of the declaration.
- **`variant`** (`str`) –

  Reflection variant recorded by TypeDoc.

### children

```
children: list[Reflection] = field(default_factory=list)
```

Child reflections.

### comment

```
comment: Comment | None = None
```

Documentation comment associated with the reflection.

### final\_target

```
final_target: Reflection
```

Final reflection reached by following reference targets.

### flags

```
flags: dict = field(default_factory=dict)
```

Reflection flags recorded by TypeDoc.

### groups

```
groups: list[Group] = field(default_factory=list)
```

Named groups of child reflections.

### id

```
id: int
```

Unique reflection ID within the project.

### implemented\_by

```
implemented_by: list[Type] | None = None
```

Types that implement the declaration.

### kind

```
kind: ReflectionKind
```

Kind of the reflection.

### name

```
name: str
```

Name of the reflection.

### parent

```
parent: Reflection | None = None
```

Parent reflection, or `None` for a root reflection.

### path

```
path: str
```

Slash-separated symbol path, with `index` modules omitted.

### resolved\_groups

```
resolved_groups: list[Group]
```

Groups with child IDs replaced by their reflections.

### resolved\_target

```
resolved_target: Reflection
```

Referenced reflection resolved through the symbol map.

### root

```
root: Reflection
```

The root ancestor of the reflection tree.

### root\_module

```
root_module: Reflection
```

The highest ancestor below the project, or this reflection if it has no parent.

### source\_contents

```
source_contents: str
```

Source lines joined together, with trailing whitespace and an opening brace removed.

### sources

```
sources: list[Source] = field(default_factory=list)
```

Source locations of the reflection.

### symbol\_map

```
symbol_map: dict[int, Reflection]
```

Reflections indexed by ID, inherited from the parent when available.

### type

```
type: Type
```

Type represented by the alias.

### type\_parameters

```
type_parameters: list[TypeParameter] | None = None
```

Generic type parameters of the declaration.

### variant

```
variant: str
```

Reflection variant recorded by TypeDoc.

## TypeKind

Bases: `Enum`

Kinds of TypeScript types represented by TypeDoc.

Attributes:

- **`ARRAY`** –

  An array type.
- **`INTERSECTION`** –

  An intersection of types.
- **`INTRINSIC`** –

  A built-in TypeScript type.
- **`LITERAL`** –

  A literal value type.
- **`MAPPED`** –

  A mapped type.
- **`OPERATOR`** –

  A type operator expression.
- **`QUERY`** –

  A type query.
- **`REFERENCE`** –

  A reference to a named type.
- **`REFLECTION`** –

  A type described by a reflection declaration.
- **`TUPLE`** –

  A tuple type.
- **`UNION`** –

  A union of types.

### ARRAY

```
ARRAY = 'array'
```

An array type.

### INTERSECTION

```
INTERSECTION = 'intersection'
```

An intersection of types.

### INTRINSIC

```
INTRINSIC = 'intrinsic'
```

A built-in TypeScript type.

### LITERAL

```
LITERAL = 'literal'
```

A literal value type.

### MAPPED

```
MAPPED = 'mapped'
```

A mapped type.

### OPERATOR

```
OPERATOR = 'typeOperator'
```

A type operator expression.

### QUERY

```
QUERY = 'query'
```

A type query.

### REFERENCE

```
REFERENCE = 'reference'
```

A reference to a named type.

### REFLECTION

```
REFLECTION = 'reflection'
```

A type described by a reflection declaration.

### TUPLE

```
TUPLE = 'tuple'
```

A tuple type.

### UNION

```
UNION = 'union'
```

A union of types.

## TypeLiteral

```
TypeLiteral(
    *,
    id: int,
    name: str,
    variant: str,
    comment: Comment | None = None,
    children: list[Reflection] = list(),
    flags: dict = dict(),
    groups: list[Group] = list(),
    sources: list[Source] = list(),
    parent: Reflection | None = None,
    type: Type | None = None,
    signatures: list[CallSignature] | None = None,
    index_signatures: list[IndexSignature] | None = None,
)
```

Bases: `Reflection`

A type literal with its members and signatures.

Attributes:

- **`children`** (`list[Reflection]`) –

  Child reflections.
- **`comment`** (`Comment | None`) –

  Documentation comment associated with the reflection.
- **`final_target`** (`Reflection`) –

  Final reflection reached by following reference targets.
- **`flags`** (`dict`) –

  Reflection flags recorded by TypeDoc.
- **`groups`** (`list[Group]`) –

  Named groups of child reflections.
- **`id`** (`int`) –

  Unique reflection ID within the project.
- **`index_signatures`** (`list[IndexSignature] | None`) –

  Index signatures of the declaration.
- **`kind`** (`ReflectionKind`) –

  Kind of the reflection.
- **`name`** (`str`) –

  Name of the reflection.
- **`parent`** (`Reflection | None`) –

  Parent reflection, or `None` for a root reflection.
- **`path`** (`str`) –

  Slash-separated symbol path, with `index` modules omitted.
- **`resolved_groups`** (`list[Group]`) –

  Groups with child IDs replaced by their reflections.
- **`resolved_target`** (`Reflection`) –

  Referenced reflection resolved through the symbol map.
- **`root`** (`Reflection`) –

  The root ancestor of the reflection tree.
- **`root_module`** (`Reflection`) –

  The highest ancestor below the project, or this reflection if it has no parent.
- **`signatures`** (`list[CallSignature] | None`) –

  Callable signatures of the reflection.
- **`source_contents`** (`str`) –

  Source lines joined together, with trailing whitespace and an opening brace removed.
- **`sources`** (`list[Source]`) –

  Source locations of the reflection.
- **`symbol_map`** (`dict[int, Reflection]`) –

  Reflections indexed by ID, inherited from the parent when available.
- **`type`** (`Type | None`) –

  Type associated with the reflection.
- **`variant`** (`str`) –

  Reflection variant recorded by TypeDoc.

### children

```
children: list[Reflection] = field(default_factory=list)
```

Child reflections.

### comment

```
comment: Comment | None = None
```

Documentation comment associated with the reflection.

### final\_target

```
final_target: Reflection
```

Final reflection reached by following reference targets.

### flags

```
flags: dict = field(default_factory=dict)
```

Reflection flags recorded by TypeDoc.

### groups

```
groups: list[Group] = field(default_factory=list)
```

Named groups of child reflections.

### id

```
id: int
```

Unique reflection ID within the project.

### index\_signatures

```
index_signatures: list[IndexSignature] | None = None
```

Index signatures of the declaration.

### kind

```
kind: ReflectionKind
```

Kind of the reflection.

### name

```
name: str
```

Name of the reflection.

### parent

```
parent: Reflection | None = None
```

Parent reflection, or `None` for a root reflection.

### path

```
path: str
```

Slash-separated symbol path, with `index` modules omitted.

### resolved\_groups

```
resolved_groups: list[Group]
```

Groups with child IDs replaced by their reflections.

### resolved\_target

```
resolved_target: Reflection
```

Referenced reflection resolved through the symbol map.

### root

```
root: Reflection
```

The root ancestor of the reflection tree.

### root\_module

```
root_module: Reflection
```

The highest ancestor below the project, or this reflection if it has no parent.

### signatures

```
signatures: list[CallSignature] | None = None
```

Callable signatures of the reflection.

### source\_contents

```
source_contents: str
```

Source lines joined together, with trailing whitespace and an opening brace removed.

### sources

```
sources: list[Source] = field(default_factory=list)
```

Source locations of the reflection.

### symbol\_map

```
symbol_map: dict[int, Reflection]
```

Reflections indexed by ID, inherited from the parent when available.

### type

```
type: Type | None = None
```

Type associated with the reflection.

### variant

```
variant: str
```

Reflection variant recorded by TypeDoc.

## TypeParameter

```
TypeParameter(
    *,
    id: int,
    name: str,
    variant: str,
    comment: Comment | None = None,
    children: list[Reflection] = list(),
    flags: dict = dict(),
    groups: list[Group] = list(),
    sources: list[Source] = list(),
    parent: Reflection | None = None,
    type: Type | None = None,
    default: Type | None = None,
)
```

Bases: `Reflection`

A generic type parameter with an optional constraint and default.

Attributes:

- **`children`** (`list[Reflection]`) –

  Child reflections.
- **`comment`** (`Comment | None`) –

  Documentation comment associated with the reflection.
- **`default`** (`Type | None`) –

  Default type used when no type argument is supplied.
- **`final_target`** (`Reflection`) –

  Final reflection reached by following reference targets.
- **`flags`** (`dict`) –

  Reflection flags recorded by TypeDoc.
- **`groups`** (`list[Group]`) –

  Named groups of child reflections.
- **`id`** (`int`) –

  Unique reflection ID within the project.
- **`kind`** (`ReflectionKind`) –

  Kind of the reflection.
- **`name`** (`str`) –

  Name of the reflection.
- **`parent`** (`Reflection | None`) –

  Parent reflection, or `None` for a root reflection.
- **`path`** (`str`) –

  Slash-separated symbol path, with `index` modules omitted.
- **`resolved_groups`** (`list[Group]`) –

  Groups with child IDs replaced by their reflections.
- **`resolved_target`** (`Reflection`) –

  Referenced reflection resolved through the symbol map.
- **`root`** (`Reflection`) –

  The root ancestor of the reflection tree.
- **`root_module`** (`Reflection`) –

  The highest ancestor below the project, or this reflection if it has no parent.
- **`source_contents`** (`str`) –

  Source lines joined together, with trailing whitespace and an opening brace removed.
- **`sources`** (`list[Source]`) –

  Source locations of the reflection.
- **`symbol_map`** (`dict[int, Reflection]`) –

  Reflections indexed by ID, inherited from the parent when available.
- **`type`** (`Type | None`) –

  Type constraint of the generic parameter.
- **`variant`** (`str`) –

  Reflection variant recorded by TypeDoc.

### children

```
children: list[Reflection] = field(default_factory=list)
```

Child reflections.

### comment

```
comment: Comment | None = None
```

Documentation comment associated with the reflection.

### default

```
default: Type | None = None
```

Default type used when no type argument is supplied.

### final\_target

```
final_target: Reflection
```

Final reflection reached by following reference targets.

### flags

```
flags: dict = field(default_factory=dict)
```

Reflection flags recorded by TypeDoc.

### groups

```
groups: list[Group] = field(default_factory=list)
```

Named groups of child reflections.

### id

```
id: int
```

Unique reflection ID within the project.

### kind

```
kind: ReflectionKind
```

Kind of the reflection.

### name

```
name: str
```

Name of the reflection.

### parent

```
parent: Reflection | None = None
```

Parent reflection, or `None` for a root reflection.

### path

```
path: str
```

Slash-separated symbol path, with `index` modules omitted.

### resolved\_groups

```
resolved_groups: list[Group]
```

Groups with child IDs replaced by their reflections.

### resolved\_target

```
resolved_target: Reflection
```

Referenced reflection resolved through the symbol map.

### root

```
root: Reflection
```

The root ancestor of the reflection tree.

### root\_module

```
root_module: Reflection
```

The highest ancestor below the project, or this reflection if it has no parent.

### source\_contents

```
source_contents: str
```

Source lines joined together, with trailing whitespace and an opening brace removed.

### sources

```
sources: list[Source] = field(default_factory=list)
```

Source locations of the reflection.

### symbol\_map

```
symbol_map: dict[int, Reflection]
```

Reflections indexed by ID, inherited from the parent when available.

### type

```
type: Type | None = None
```

Type constraint of the generic parameter.

### variant

```
variant: str
```

Reflection variant recorded by TypeDoc.

## TypedocDecoder

```
TypedocDecoder(*args: Any, **kwargs: Any)
```

Bases: `JSONDecoder`

JSON decoder.

Parameters:

- ### **`*args`**

  (`Any`, default: `()` ) –

  Arguments passed to parent init method.
- ### **`*kwargs`**

  (`Any`, default: `{}` ) –

  Keyword arguments passed to parent init method.

## Variable

```
Variable(
    *,
    id: int,
    name: str,
    variant: str,
    comment: Comment | None = None,
    children: list[Reflection] = list(),
    flags: dict = dict(),
    groups: list[Group] = list(),
    sources: list[Source] = list(),
    parent: Reflection | None = None,
    type: Type,
    default_value: str | None = None,
)
```

Bases: `Reflection`

A TypeScript variable reflection.

Attributes:

- **`children`** (`list[Reflection]`) –

  Child reflections.
- **`comment`** (`Comment | None`) –

  Documentation comment associated with the reflection.
- **`default_value`** (`str | None`) –

  Default value as TypeScript source text.
- **`final_target`** (`Reflection`) –

  Final reflection reached by following reference targets.
- **`flags`** (`dict`) –

  Reflection flags recorded by TypeDoc.
- **`groups`** (`list[Group]`) –

  Named groups of child reflections.
- **`id`** (`int`) –

  Unique reflection ID within the project.
- **`kind`** (`ReflectionKind`) –

  Kind of the reflection.
- **`name`** (`str`) –

  Name of the reflection.
- **`parent`** (`Reflection | None`) –

  Parent reflection, or `None` for a root reflection.
- **`path`** (`str`) –

  Slash-separated symbol path, with `index` modules omitted.
- **`resolved_groups`** (`list[Group]`) –

  Groups with child IDs replaced by their reflections.
- **`resolved_target`** (`Reflection`) –

  Referenced reflection resolved through the symbol map.
- **`root`** (`Reflection`) –

  The root ancestor of the reflection tree.
- **`root_module`** (`Reflection`) –

  The highest ancestor below the project, or this reflection if it has no parent.
- **`source_contents`** (`str`) –

  Source lines joined together, with trailing whitespace and an opening brace removed.
- **`sources`** (`list[Source]`) –

  Source locations of the reflection.
- **`symbol_map`** (`dict[int, Reflection]`) –

  Reflections indexed by ID, inherited from the parent when available.
- **`type`** (`Type`) –

  Type of the variable.
- **`variant`** (`str`) –

  Reflection variant recorded by TypeDoc.

### children

```
children: list[Reflection] = field(default_factory=list)
```

Child reflections.

### comment

```
comment: Comment | None = None
```

Documentation comment associated with the reflection.

### default\_value

```
default_value: str | None = None
```

Default value as TypeScript source text.

### final\_target

```
final_target: Reflection
```

Final reflection reached by following reference targets.

### flags

```
flags: dict = field(default_factory=dict)
```

Reflection flags recorded by TypeDoc.

### groups

```
groups: list[Group] = field(default_factory=list)
```

Named groups of child reflections.

### id

```
id: int
```

Unique reflection ID within the project.

### kind

```
kind: ReflectionKind
```

Kind of the reflection.

### name

```
name: str
```

Name of the reflection.

### parent

```
parent: Reflection | None = None
```

Parent reflection, or `None` for a root reflection.

### path

```
path: str
```

Slash-separated symbol path, with `index` modules omitted.

### resolved\_groups

```
resolved_groups: list[Group]
```

Groups with child IDs replaced by their reflections.

### resolved\_target

```
resolved_target: Reflection
```

Referenced reflection resolved through the symbol map.

### root

```
root: Reflection
```

The root ancestor of the reflection tree.

### root\_module

```
root_module: Reflection
```

The highest ancestor below the project, or this reflection if it has no parent.

### source\_contents

```
source_contents: str
```

Source lines joined together, with trailing whitespace and an opening brace removed.

### sources

```
sources: list[Source] = field(default_factory=list)
```

Source locations of the reflection.

### symbol\_map

```
symbol_map: dict[int, Reflection]
```

Reflections indexed by ID, inherited from the parent when available.

### type

```
type: Type
```

Type of the variable.

### variant

```
variant: str
```

Reflection variant recorded by TypeDoc.

## get\_logger

```
get_logger(name: str) -> _Logger
```

Create and return a new logger instance.

Parameters:

- ### **`name`**

  (`str`) –

  The logger name.

Returns:

- `_Logger` –

  The logger.

## get\_parser

```
get_parser() -> ArgumentParser
```

Return the CLI argument parser.

Returns:

- `ArgumentParser` –

  An argparse parser.

## load

```
load(
    typedoc_command: str | list[str],
    working_directory: str = ".",
) -> Project
```

Load TypeScript API data using TypeDoc.

Parameters:

- ### **`typedoc_command`**

  (`str | list[str]`) –

  Name/path of the 1`typedoc` executable, or a command as list.
- ### **`working_directory`**

  (`str`, default: `'.'` ) –

  Where to execute the command.

Returns:

- `Project` –

  Top-level project object containing API data.

## main

```
main(args: list[str] | None = None) -> int
```

Run the main program.

This function is executed when you type `griffe-typedoc` or `python -m griffe_typedoc`.

Parameters:

- ### **`args`**

  (`list[str] | None`, default: `None` ) –

  Arguments passed from the command line.

Returns:

- `int` –

  An exit code.

## patch\_loggers

```
patch_loggers(
    get_logger_func: Callable[[str], Any],
) -> None
```

Patch loggers.

Parameters:

- ### **`get_logger_func`**

  (`Callable[[str], Any]`) –

  A function accepting a name as parameter and returning a logger.
