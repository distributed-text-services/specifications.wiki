This is a decision tree for the following issue:

https://github.com/distributed-text-services/collection-api/issues/70

It is based on text proposed by Thibault.  For each item, please enter your name, with an annotation saying one of the following:
* "prefer", whether you prefer the proposed text or something else
* "can live with", meaning this is not your preference but you would accept it
* "cannot live with", meaning this is a deal breaker for you
* "correction", with text to correct a technical error
* "concur", meaning you can live with whatever the group decides
I will provide examples using my own name.  Looking at everyone's feedback we will try to find areas of consensus.

# Default media type for document endpoints

1. A DTS API must be able to reply with application/tei+xml content on the passage/document endpoint(s)
* *Jonathan*: Can live with the above text.  This works fine if the API is designed only to read documents and passages in a small number of formats, but would mean the API does not work for my applications.  If we choose this route, we may want to consider limiting the TEI formats that a client should be expected to know.  Few clients will be able to handle every possible TEI document.
* *Jonathan*: Prefer the following: leave the media type up to the server, let servers and clients use content mediation.  Perhaps say that a server must be able to serve a TEI document if it is available.
2. A DTS API can serve any other content types
* *Jonathan*: Question - Under what circumstances would we allow this?  If a server must provide application/tei+xml, and that is the usage we foresee, why allow this?
3. In case of XML media type, the response must be well-formed xml
4. In case of a TEI Media Type, the response must be well-formed XML
5. In case of a TEI Media Type, the response must either be a full TEI document or a fragment
* *Jonathan*: Question: Well-formed fragment?  Well-balanced fragment?  It should probably be one of the two.
6. In case of a TEI Media Type, the response should be valid TEI Fragment
* *Jonathan*: Question: Well-formed fragment?  Well-balanced fragment?  It should probably be one of the two.

# Default media type for fragments (e.g. in query / fulltext responses)

7. the use of <ab type="extractedFragment"> or similar
* *Jonathan*: I prefer this.
8. the use of an existing wrapper outside of TEI
* *Jonathan*: I can live with this.
9. the use of a new wrapper for DTS
* *Jonathan*: I can live with this.
10. the request for a new tag in TEI
* *Jonathan*: I prefer not to wait for TEI to do anything new.