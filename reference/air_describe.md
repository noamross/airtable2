# Generate descriptive metadata

Creates a data.frame that describes the base.

## Usage

``` r
air_describe(
  title = NA_character_,
  creator = NA_character_,
  created = NA_character_,
  primary_contact = NA_character_,
  email = NA_character_,
  description = NA_character_,
  contributor = NA_character_,
  identifier = NA_character_,
  license = NA_character_,
  ...
)
```

## Arguments

- title:

  String. Title is a property that refers to the name or names by which
  a resource is formally known.

- creator:

  String. Person or people who created the base

- created:

  String. Date the base was created

- primary_contact:

  String. Person or entity primarily responsible for making the content
  of a resource

- email:

  String. Email of primary_contact

- description:

  String. This property refers to the description of the content of a
  resource. The description is a potentially rich source of indexable
  terms and assist the users in their selection of an appropriate
  resource.

- contributor:

  String. An entity (person, organization, etc.) responsible for making
  contributions to the resource.

- identifier:

  String. An unambiguous reference to the resource within a given
  context, likely a persistent identifier (DOI, etc.).

- license:

  String. A legal document giving official permission to do something
  with the resource. "CC BY 4.0" See [SPDX License
  List](https://spdx.org/licenses/)

- ...:

  String. Additional descriptive metadata elements. See details.
  Additional elements can be added as name pair values e.g.
  `isPartOf = "https://doi.org/00.00000/MyPaper01", isReferencedBy = "https://doi.org/10.48321/MyDMP01"`

## Value

tibble with descriptive metadata

## Details

Descriptive metadata provides information about the base as a whole: who
created it, why, when, keywords, what license governs data use, etc.
Descriptive metadata facilitates data reuse by providing a point of
contact for future users, as well as attributes that allow the data to
be entered into searchable catalogs or archives.

All Airtable plans have a limited capacity for storing revision history
and contribution. Users may also be removed from an organizational
account or provide an anonymized (or no-longer-functioning) email when
creating their airtable credentials. These factors make it difficult for
future users to determine who to contact for questions related to a
particular base. This functions provides a durable alternative to the
ephemeral metadata features built into Airtable.

See [dublin
core](https://www.dublincore.org/resources/userguide/creating_metadata/)
or [datacite](https://datacite-metadata-schema.readthedocs.io/en/4.7/)
for inspiration for additional attributes.

## Examples

``` r

air_describe(title = "My Awesome Base" ,
 primary_contact= "Base Creator/Maintainer",
 email = "email@example.com",
 description = "This base contains my awesome data
 from a project studying XXX in YYY. Data in the base were collected
 from 1900-01-01 to 1990-01-01 by researchers at Some Long Term Project.",
 isPartOf = "https://doi.org/10.48321/MyDMP01",
 isReferencedBy = "https://doi.org/10.5072/zenodo_sandbox.1062705"
 )
#> # A tibble: 1 × 12
#>   desc_key title   creator created primary_contact email description contributor
#>      <int> <chr>   <chr>   <chr>   <chr>           <chr> <chr>       <chr>      
#> 1        1 My Awe… NA      NA      Base Creator/M… emai… "This base… NA         
#> # ℹ 4 more variables: identifier <chr>, license <chr>, isPartOf <chr>,
#> #   isReferencedBy <chr>

```
