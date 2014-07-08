For obvious reasons, user logins are required to data entry and administrative functions. There are (conceptually) four levels of access:

| Access    | Should be used by  | Grants access to | Is capable of |
| --------- | ------------------ | ---------------- | ------------- |
| Public    | The public         | Publicly available information. | Viewing things, and submitting new ballots/feedback if that function is enabled. |
| Monkey    | Data entry helpers | Specialised data entry (ballots and feedback). | Entering and confirming ballots and feedback. |
| Superuser | Adjudication core  | The Tabbycat admin interface. | Generating draws, editing ballots, feedback and adjudicator scores, checking in ballots and people.
| Staff     | Tab director       | Everything above, plus the Django admin interface. | Editing the database directly. |

### A word of advice
If the adjudication core and tab directors will be helping with data entry, you should create a "monkey" account for them as well. These people will then have two accounts each: one with monkey access, which is used for data entry, and one with superuser access, which is used for everything else.

Specifically, the Tabbycat admin interface should **not**, in general, actually be used for data entry. That interface doesn't include some checks that are important for data integrity assurance. It should be used only to override the normal [[data entry]] procedure, for example, to unconfirm a ballot or edit a score.

The Django admin interface should certainly not be used except where it is actually necessary. There are a few functions which require this, but as a principle, it shouldn't be used as a matter of course.
