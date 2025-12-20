#### 4.5.1.1 ActivityStreams 2.0 — Compliance Summary

We have aimed to follow the core recommendations of the W3C ActivityStreams 2.0 standard for activity logging and notifications. We focused on practical, internal compatibility with ActivityStreams type consumers. Each logged activity consistently includes an `@context`, a top-level `type`, structured `actor` and `object` entities, and a `published` timestamp.

Although the current implementation is compliant for an internal system, some interoperability recommendations are not strictly enforced. These include using IRIs for identifiers, omitting `null` properties in serialized JSON, and validating activity types against the official ActivityStreams vocabulary. These deviations are intentional and acceptable within a closed-system, where activities are used by internal logging and notification  rather than external services.

| Requirement | ActivityStreams / JSON-LD Reference |
|-------------|------------------------------------|
| **1. Context and Core Properties** | Activities include `@context`, `type`, `actor`, `object`, and `published`, matching the ActivityStreams core activity structure. |
| **2. Timestamp Format** | The `published` field is generated in ISO-8601 format using the Java `Instant` API, satisfying temporal representation requirements. |
| **3. Omission of Null Properties** | JSON-LD best practices recommend omitting absent properties rather than serializing `null`. The current implementation may emit `null` values (e.g., `target`) but this does not impact internal consumers. |
| **4. Identifier Representation** | ActivityStreams favors IRIs or `@id` values for identifying actors and objects. The implementation uses application-level identifiers (e.g., usernames), which is sufficient for internal use |
| **5. Activity Type Vocabulary** | Activity types are passed as free-form strings rather than validated against the ActivityStreams vocabulary. This provides flexibility but reduces strict semantic compliance. |
| **6. Serialization Configuration** | A default Jackson `ObjectMapper` is used. |
| **7. Error Handling and Logging** | Errors during activity logging are caught and logged, ensuring system robustness. |
| **8. Notification Integration** | Activities are correctly translated into persistent user notifications, preserving a clear link between activity events and user-facing updates. |









# Evidence
- [Implementing preview for activity logging](https://github.com/bounswe/bounswe2025group5/pull/799)
- [Profile Picture field for activity logging](https://github.com/bounswe/bounswe2025group5/pull/829)
- [Fixing the comment preview](https://github.com/bounswe/bounswe2025group5/pull/842)

# Implementation: We introduced a preview field to capture a description of events. This fulfills the standard’s requirement for the summary property, which is intended to provide a human-readable description of an activity. This allows our system to present "human interpretation" data alongside machine-readable JSON-LD.
j

| Team Member | Contributions (Summary) | Major PRs/Issues |
|-------------|------------------------|--------------------|
| Ali Bartu Konca | Added user deletion functionality, dealt with all aspects of activity logging and notification sending in accordance with Activity Streams 2.0, created the project plan, worked on the demo scenerios, presented the app and prepared mock data, prepared unit tests, changed notification structure to reduce request overhead, helped with the releases, worked on setting the domain, worked on server migration and HTTPS configuration, reviewed all backend code written Cengiz Bilal Sarı, implemented triggers for badges, helped swagger API documentation, wrote about Activity Streams 2.0 compliance  | [#PR404](https://github.com/bounswe/bounswe2025group5/pull/404), [#IS425](https://github.com/bounswe/bounswe2025group5/issues/425) [#PR417](https://github.com/bounswe/bounswe2025group5/pull/417),  [#IS456](https://github.com/bounswe/bounswe2025group5/issues/456), [#PR622](https://github.com/bounswe/bounswe2025group5/pull/622) [#PR655](https://github.com/bounswe/bounswe2025group5/pull/655), [#PR659](https://github.com/bounswe/bounswe2025group5/pull/659), [#PR712](https://github.com/bounswe/bounswe2025group5/pull/712), [#IS736](https://github.com/bounswe/bounswe2025group5/issues/736), [#PR799](https://github.com/bounswe/bounswe2025group5/pull/799), [#PR815](https://github.com/bounswe/bounswe2025group5/pull/815), [#PR823](https://github.com/bounswe/bounswe2025group5/issues/823) | 

