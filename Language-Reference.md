The Document is for describing Rail.
# 1.  WhiteLine

```rail
(nothing here)
```

# 2. Omission

## 2.1 PlaceHoder

```rail
: 
```

## 2.2 Comment

```rail
: *
```

# 3. Element

`_` or a `str` with no whitespace.

```rail
*
```

# 4. Rail

A Rail is a mapping with a `=`.

```rail
* = *
```

# 5. Reference

## 5.1. Defination

Define a Reference with a Element.

```rail
< *
```

 Define a Reference with a Rail.

```rail
< * = *
```

Define a Referense with a Rail which accpets a Parrament.

```rail
< * = * ? *
```

## 5.2 Implementation

Implement a Referemce as a Rail.

```rail
* < *
```

Implement a Reference as a Rail with a Parrament.

```rail
* < * ! *
```

# 6. Category

A Category with a Element.

```rail
+ *
```

A Category with a Rail.

```rail
+ * = *
```

Implement a Reference for a Category.

```rail
+ * < *
```

Implement a Reference for a Category with a Parrament.

```rail
+ * < * ! *
```

# 7. Aggregate

## 7.1. Defination

Defina a Aggregate with a Element.

```rail
> *
```

Define a Aggregate with a Rail.

```rail
> * = *
```

Implement a Reference for an Aggregate.

```rail
> * < *
```

Implement a Referencr for an Aggregate with a Parrament.

```rail
> * < * ! *
```

## 7.2. Implementation

Implement a Aggregate with a Element.

```rail
* >
```

# 8. Import

Import a file in place with its FileName.

```rail
# *
```