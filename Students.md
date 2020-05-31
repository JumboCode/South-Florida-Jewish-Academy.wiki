This is the students page, where you have a variety of options to view the students.

## Searching
At the top of the page, you will notice that you can search for a particular student. This search uses a regular expression that allows you to query, without case sensitivity, for students' first names and last names. This query works within a string as well. Eg. a query for 'en' will find students named 'Ben' or 'Henry'

## Filtering
You can also filter on the students, bringing up only students that fit the corresponding filter. Clicking a filter will apply the filter, and only students matching that particular filter will be displayed. If no filters are selected, all students will be displayed. By default, archived students are not displayed. 

## Forms
You can also filter on the forms, changing the students appearing in the whole set _as well_ as the 'Completed Forms' computation. Without any forms in the 'Forms' filter checked, all students and all students' forms will be displayed. The denominator of 'Completed Forms' will be the total number of forms corresponding to the particular student. If a form is clicked, _only_ students that have that form assigned to them will be displayed and be available to be sorted on. Additionally, the denominator of 'Completed Forms' will be the _only_ the forms that match the selected form(s). For example, if a student had Form A and Form B, and Form A was complete, it would originally be 1/2 completed. But, if the Form A filter is applied, it will show 1/1 complete -- 1 of the Form As is complete. If only the Form B filter is applied, it will show 0/1 complete -- 0 of the Form Bs is complete. If both Form A and Form B filters are applied, then it will return to 1/2 complete.

## Sorting
Clicking the hidden icon (that appears on hover) will allow you to sort alphabetically or reverse-alphabetically on the particular column. Sorting on the 'Completed Forms' column will sort by percentage complete.

## Archiving
The archival options is only available with the administrator role. Clicking the archive button will archive the student and turn their row red. Since the 'archive' filter is disabled by default, this will make the student disappear. Archiving students will disable any editing of the student in any shape or form. Student forms cannot be edited; student forms cannot be reset; student info or parent info cannot be edited.

## Bulk Form Resending
Activating the 'Resend Forms' toggle will active toggles that appear to the left the students' first names. You can select students by clicking on the respective checkboxes or clicking the top to select all/select none of the students. After clicking one or more students, click the 'resend forms' to pull up the popup.

The popup will allow you select forms from a list of forms to add to the students. If the student already has the form assigned, an email will still be sent to remind their parents. All students without the form previously will now be assigned the form. If no forms are selected, an update email will be sent with no impact on the students' forms.