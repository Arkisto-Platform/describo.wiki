
- [Data Packs](#data-packs)
- [Requirements](#requirements)

# Data Packs

A data pack is simply a pre-defined array of JSON-LD objects that can be used as the value of a property. Consider a country definition:

```
[
  {
      "@type":"Country",
      "@id":"https://www.ethnologue.com/country/AD",
      "name":"Andorra",
      "alternateName":"AD"
  }
]
```

Rather than have a user enter in a country definition we can pre-populate a list of entries they can select from. In this case, a countries list has been produced from the data at www.ethnologue.com and made available at [https://raw.githubusercontent.com/UTS-eResearch/describo-data-packs/master/ISO-639-6-country-data/iso-639-6-country-data-pack.json](https://raw.githubusercontent.com/UTS-eResearch/describo-data-packs/master/ISO-639-6-country-data/iso-639-6-country-data-pack.json).

In fact, describo has a repository of data packs available at https://github.com/UTS-eResearch/describo-data-packs/ or you can provide your own set of canned configuration specific to your domain.

# Requirements

* A data pack must be a valid json file with an array of JSON-LD objects
* Each object must have `@id`, `@type` and `name` properties. If any object in the pack is missing any of those properties the whole pack will be rejected.
* Each object can define any properties that make sense for that item. Further, the properties are not limited to schema.org properties only. You can use custom ontologies as the item will be used as is without any manipulation.
* Good candidates for data packs are things that benefit from controlled vocabularies for your domain or other common blobs like device information or defined user lists. However, Describo does not limit what you put into a data pack provided it satisfies the requirements above.