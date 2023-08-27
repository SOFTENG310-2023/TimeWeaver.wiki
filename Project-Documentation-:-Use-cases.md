The following use-cases are designed to provide a comprehensive understanding of the primary interactions and functionalities within the TimeWeaver platform. They illustrate typical user scenarios and outline the steps undertaken by users to accomplish specific goals, offering both new and existing users insights into the core capabilities of the system. Whether you're trying to understand how TimeWeaver addresses scheduling challenges or looking to maximize its features, these use-cases will serve as a valuable guide.

## **Use-Case 1: Uploading timetable via an iCal link**

**Title:** Upload Individual Timetable via iCal link

**Use-Case ID:** UC001

**Primary Actor:** Student

**Preconditions:** 
- Student has TimeWeaver running on the web browser.
- Student has their ical link copied to clipboard.

**Basic Flow:**
1. Student navigates to the top navigation bar and clicks on the "Add Person" button.
2. Student selects the "Upload an iCal link" button from the pop-up modal that appears.
3. Student enters their name in the "Name" textbox and pastes their ical link into the "ICal link" textbox.
4. Student clicks on "Done" button.
5. System processes the request.
6. Student can see their name in the top-right navigation bar, confirming successful submission.

**Postconditions:** 
-Student's timetable is added in TimeWeaver.

## **Use-Case 2: Manually Adding Calendar**

**Title:** Manually Add Calendar

**Use-Case ID:** UC002

**Primary Actor:** Student

**Preconditions:** 
- Student has TimeWeaver running in their browser.

**Basic Flow:**
1. Student navigates to the "Add Person" button in the top navigation bar.
2. Student selects "Add calendar manually" from the pop-up modal that appears.
3. Another pop-up modal appears prompting the user to enter their name along with an empty calendar.
4. Student clicks on specific time-slots to indicate the times they are busy.
5. System highlights the selected time-slots with colour and saves them as "busy" for that user.
6. Student reviews their schedule for accuracy.
7. Student clicks "Done" to finalize and save their manually entered schedule.

**Postconditions:**
- The student's manually added schedule is now integrated into TimeWeaver and can be considered when merging timetables with other users.

## Use-Case 3: View Combined Timetable for Group Availability

**Title:** View Combined Group Timetable

**Use-Case ID:** UC003

**Primary Actor:** Student

**Preconditions:** 
- Student has TimeWeaver running in their browser.
- Individual schedules of attendees have been uploaded as ICal links or manually added into TimeWeaver.

**Basic Flow:** 
1. Student navigates to and clicks on the "Combined Calendar" buttton.
2. TimeWeaver processes the schedules of the attendees whose timetable has been added.
3. System displays a merged view of all calendars, highlighting mutual availabilities.
4. Student reviews the combined timetable to identify slots where all (or majority of) attendees are available.
5. Student can then schedule meetings based on the highlighted mutual availabilities.

**Postconditions:** 
- The student has a clear view of mutual availabilities and can organize meetings accordingly.

