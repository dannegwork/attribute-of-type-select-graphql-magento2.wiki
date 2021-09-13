As an integration choice, the approach is:

1. Add a new [_Magento\Framework\GraphQlSchemaStitching\Reader virtual Type_ (ex: **productAttributeOfTypeSelectReader**)](https://github.com/dannegwork/attribute-of-type-select-graphql-magento2/blob/1.0.0/etc/di.xml#L12)
   
   * it can be designed as a preference for _productDynamicAttributeReader_ or as an additional _reader_
   * it can be extended to include conditionals/flags to [which attributes](https://github.com/dannegwork/attribute-of-type-select-graphql-magento2/blob/1.0.0/Model/Config/AttributeOfTypeSelectReader.php#L84) what custom resolver to apply  

2. Create the [_GraphQL type resolver_](https://github.com/dannegwork/attribute-of-type-select-graphql-magento2/blob/1.0.0/Model/Resolver/Product/Attribute/OfTypeSelect.php)

   * it is also declared in the [schema.graphqls](https://github.com/dannegwork/attribute-of-type-select-graphql-magento2/blob/1.0.0/etc/schema.graphqls#L6)

3. Create a [_resource collection_](https://github.com/dannegwork/attribute-of-type-select-graphql-magento2/blob/1.0.0/Model/ResourceModel/Attribute/OfTypeSelect/Collection.php) to add required content on the entity.

    * configurable (change entity type)
  