The collections `hasRoles` capability is intended to enable the publisher of a collection to assert that a member item of a collection has one or more special roles __in the context of that collection__. Two important assumptions motivate this design:

1. Member items of a collection can exist on their own outside of any given collection and may belong to multiple unrelated collections, published by the same or different publishers

2. An item may take on a special meaning that only applies within the context of a given collection

## Original Intent

The follow two use cases drove the original thinking behind the design:

In the CTS model, a Work is a collection which contains multiple editions and translations as member items. The publisher of a CTS collection may want to designate one of these editions as the 'default' edition to be served for a work. Which edition is the 'default' may change over time as new editions are added to the collection.  

In the SCTA model, expressions contain collections of manifestations. One of those manifestations may be deemed the "canonical" manifestation within the context of that collection. 

In these two use cases, "default" and "canonical" are similar but may not convey the exactly same meaning, nor the same implications for clients of the collection. But each are special roles that apply to member items only in relation to their presence in the collection.  

## Extended Usage

The Beta maṣāḥǝft model has collections contained up of members which each have a different relationship to the parent collection.  For example a collection of hymns has member items with relationships to the parent collection such as saws:formsPartOf, saws:isAttributedToAuthor, saws:follows, ecrm:P129_is_about. 


