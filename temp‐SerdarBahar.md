## 4.4 User Interface / User Experience 
### 4.4.1 Artifacts 
#### 4.4.1.1 Link to Frontend Code: [Link] 
#### 4.4.1.2 Screenshots: 
  - [Link] & [Description] 
  - [Link] & [Description] 
### 4.4.2 UX & Accessibility Analysis
#### 4.4.2.1 Accessibility & Inclusivity: 
We had already implemented several accessibility/inclusivity implementations before milestone 2 such as providing text alternatives for non-text content or maintaining a minimum contrast ratio. For milestone 3, we focused on delivering a comprehensive and seamless screen reader compatibility, namely VoiceOver for the web and TalkBack for the mobile.

#### 4.4.2.2 Ethical Considerations: 

## 4.5 Utilized Standards

### 4.5.1 Compliance Summary

#### 4.5.1.1 Web Content Accessibility Guidelines (WCAG) 2.1 AA
Since the design phase of our application, we have aimed to met several guidelines from the [WCAG 2.1 guidelines](https://www.w3.org/TR/WCAG21/) document. Although full coverage was not our aim, we have covered most of the important ones. Here is the summary of all the guidelines in WCAG 2.1 AA included in the v1.0.0 release in a list format with corresponding requirements in the [SRS](https://github.com/bounswe/bounswe2025group5/wiki/Requirements-of-CMPE451).

| Requirement | WCAG 2.1 Standard |
|-------------|-------------------|
| **2.1.2 Usability Requirements** |
| **2.1.2.5** All non-text content (images, icons, charts) shall have meaningful text alternative or label. | [**1.1.1 Non-text Content:**](https://www.w3.org/TR/WCAG21/#non-text-content) All non-text content that is presented to the user has a text alternative that serves the equivalent purpose. |
| **2.1.2.6** Minimum color contrast ratio of 4.5:1 for text and 3:1 for large text/UI shall be maintained. | [**1.4.3 Contrast (Minimum):**](https://www.w3.org/TR/WCAG21/#contrast-minimum) The visual presentation of text and images of text has a contrast ratio of at least 4.5:1 and large-scale text and images of large-scale text have a contrast ratio of at least 3:1. |
| **2.1.2.7** Interactive elements shall be fully operable via keyboard. | [**2.1.1 Keyboard:**](https://www.w3.org/TR/WCAG21/#keyboard) All functionality of the content is operable through a keyboard interface without requiring specific timings for individual keystrokes. |
| **2.1.2.8** Visible focus indicators for all interactive elements (keyboard, mouse etc.) shall be provided for all interactive elements. | [**2.4.7 Focus Visible:**](https://www.w3.org/TR/WCAG21/#focus-visible) Any keyboard operable user interface has a mode of operation where the keyboard focus indicator is visible. |
| **2.1.2.9** Navigational components shall be placed consistently through web pages. | [**3.2.3 Consistent Navigation:**](https://www.w3.org/TR/WCAG21/#consistent-navigation) Navigational mechanisms that are repeated on multiple web pages within a set of web pages occur in the same relative order each time they are repeated, unless a change is initiated by the user. |
| **2.4 Portability & Compatibility Requirements** |
| **2.4.3** The platform shall support screen readers such as NonVisual Desktop Access (NVDA) and VoiceOver. | [**4.1.2 Name, Role, Value:**](https://www.w3.org/TR/WCAG21/#name-role-value) For all user interface components, the name and role can be programmatically determined; states, properties, and values that can be set by the user can be programmatically set; and notification of changes to these items is available to user agents, including assistive technologies. |

### 4.5.2 Deep Dive

#### 4.5.2.1 Web Content Accessibility Guidelines (WCAG) 2.1 AA
For the standards 1.1.1 Non-text Content to 3.2.3 Consistent Navigation, the implementations had been already done before milestone 2. Their detailed analysis including implementation details and links to the relevant development artifacts are provided in related part in the [Customer Milestone 2 Report](https://github.com/bounswe/bounswe2025group5/wiki/Customer-Milestone-2-Report-of-CMPE-451-Fall-2025#711-requirements). How our implementation fulfills the requirements was described in detail in this document. The deep dive for the rest of the standards are in the following.

##### Name, Role, Value:
***Evidence:***
- [#743:](https://github.com/bounswe/bounswe2025group5/issues/743) The issue for the VoiceOver implementation for milestone 3 for both frontend and mobile.
- [#765:](https://github.com/bounswe/bounswe2025group5/pull/765) The PR for the VoiceOver implementation for milestone 3 in mobile.
- [#851:](https://github.com/bounswe/bounswe2025group5/pull/851) The PR for the VoiceOver implementation for milestone 3 in frontend.

***Reasoning:***
We have already did some work on this standard in previous milestone. The details for those implementations are provided in the related part in the [Customer Milestone 2 Report](https://github.com/bounswe/bounswe2025group5/wiki/Customer-Milestone-2-Report-of-CMPE-451-Fall-2025#7116-name-role-value). Similar to our work in milestone 2, we have conducted a comprehensive check on all UI components and provided missing ARIA attributes and roles such as `aria-label`, `aria-describedBy`, `aria-required` etc. By providing these attributes, we aimed to achieve a seamless VoiceOver support (or any other assistive technology, we aimed for just one for this project). Thereby, names and roles of components can be programmatically determined as stated in the guideline. We showed the availability of this property by using the VoiceOver with our web application, and presented it in our customer milestone 3 demo presentation. By fulfilling this guideline, we reached a more accessible application for people who use these assistive technologies such as visually impaired people.