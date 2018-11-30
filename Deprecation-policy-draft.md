The conversation in RIOT [#10108](https://github.com/RIOT-OS/RIOT/pull/10108) expressed the need for a deprecation policy. This document is a draft.

## Meta
As RIOT matures, it's fair for a user to ask about the stability of APIs. At the same time we need to innovate as the need arises. A deprecation policy provides assurance to the user on how we end-of-life an API so they can decide whether to upgrade RIOT to a new release.

* Compare to other projects. What do they do?
* Is deprecation married to a versioning policy for a particular API? Or is versioning a separate issue?

## Notification
Presently some API functions are marked with an **@deprecated** tag in the API documentation, for example [gcoap_req_send()](http://doc.riot-os.org/group__net__gcoap.html#ga0fc43486426aa72e478cdb5e7c7306f2). In addition, these deprecated functions are shown together on the [Deprecated List](http://doc.riot-os.org/deprecated.html) page in the documentation. This approach looks reasonable to me.

However, the reader does not know when the function actually will be removed from RIOT. Assuming we add this information, as discussed below in the _Lifetime_ section, we also should specify the last release in which the function will appear.

## Lifetime
* For how long should an artifact remain deprecated before removal?
* Can we be flexible? Might the deprecation period depend on the effort to remove or the extent of use of the artifact?

## Removal
* What is the process for actually removing an artifact? Is this part of the release mechanism for those artifacts slated for removal with a particular release?

## Publication
* How should we publish this policy? Put a file in the root directory? Add to a prominent place in the project documentation? Place it somewhere on the wiki?


