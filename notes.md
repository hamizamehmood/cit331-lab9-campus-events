# Lab 9 notes
 

## Task 1: Arrays
1. What does unset() leave behind in the keys of an indexed array?

unset() removes an element but does not renumber the remaining keys. The original key numbers stay the same.

2. Why did array_filter print keys 2, 3, 4? How do I get a fresh list?

array_filter() keeps the original keys of the matching elements. We use array_values() to reset the keys and get a fresh list starting from 0.

3. What is the PHP equivalent of JavaScript's map, filter and reduce?

array_map() is used to change each element.

array_filter() is used to select elements that match a condition.

array_reduce() is used to combine all elements into one value.

4. What does usort need as its second argument, and what does <=> return?

usort() needs a comparison function as its second argument to decide the sorting order. The <=> operator returns:

-1 if the left value is smaller.

0 if both values are equal.

1 if the left value is greater.

5. Why is an array of records the same shape as JSON?

Because both store a list of records containing key-value pairs. In PHP, each record is an associative array, while JSON stores each record as an object. This makes it easy to convert JSON into PHP arrays using json_decode().


## Task 2: Storage
1. What does LOCK_EX do and why does a web application need it?

LOCK_EX locks the file while data is being written. It makes sure two visitors do not write to the file at the same time. This helps prevent data from getting mixed up or lost.

2. What does loadEvents() return when the file is damaged? Why not let the error show?

It returns an empty array [] when the file is damaged. This prevents the application from crashing and allows the page to keep working.

3. Why is the data folder blocked with .htaccess?

The data folder is blocked to stop visitors from directly opening or downloading the events.json file through a browser. It protects the stored data from public access.

4. What did the test page print for each row?

The test page printed:
- Events before: 6
- Next ID: 7
- Saved with a temporary event: yes
- Events while the temporary one exists: 7
- findEvent(7) found it: yes
- Restored the original list: yes
- Events after restoring: 6
5. What would happen to the data if two visitors saved at the same instant without a lock?

Both visitors might write to the file at the same time. Their data could overwrite each other, causing some events to be lost or the file to become damaged.

## Task 3: List
Filter results
Address	Events shown
category=Workshop	2
when=upcoming	4
when=past	2
q=lab	3
category=Talk&when=past	0
1. What does use ($category, $when, $q, $today) do in the filter function?

It allows the filter function to use these four variables from outside the function. This helps it check the category, date, search word and today's date for each event.

2. Why is the date compared as a string ("2027-01-12" < "2027-02-01") and why does this work?

Dates are written in YYYY-MM-DD format. In this format, the year comes first, then the month, then the day. So PHP can compare the dates as strings in the correct order.

3. Why are the flash messages looked up in an array instead of printed?

The array contains only safe, approved messages. It prevents visitors from displaying harmful HTML or JavaScript by entering their own message in the URL.

4. Which array functions calculate the statistics?
- array_filter() – gets only upcoming events.
- array_column() – gets a specific column, such as seats or categories.
- array_sum() – calculates the total number of seats.
- array_count_values() – counts events in each category.
- count() – counts events and categories.

## Task 4: add
1. What is Post-Redirect-Get and which problem does it solve?

Post-Redirect-Get means after submitting a form, the server redirects the user to another page. It prevents the same form from being submitted again when the user refreshes the page, avoiding duplicate events.

2. Which function validated the seats? What does it return for "ten"?

The filter_var() function validates the seats. For "ten", it returns false because it is not a whole number.

3. How is the date validated (two checks)?

First, DateTimeImmutable::createFromFormat() checks whether the date is real and in the correct YYYY-MM-DD format. Second, it checks that the date is not in the past.

4. What was the message when I changed the category value in DevTools?

The message was: "Choose a category from the list."

5. Where should text be escaped: when it is saved or when it is printed? Why?

Text should be escaped when it is printed, not when it is saved. This keeps the original data unchanged and prevents harmful HTML or JavaScript from running on the page.

# Status codes
Address	Status	What the page shows
events.php	200	Events list opens successfully.
delete.php (typed in address bar)	405	Method Not Allowed. It says to use the Delete button.
nonexistent.php	404	Page not found.
data/events.json	403	Access forbidden. The file cannot be opened directly.
export.php	200	CSV file downloads.

## Task 5: delete and export
1. Why must delete use POST?

Delete must use POST because it changes data. GET requests can be opened accidentally by browsers or crawlers. POST makes accidental deletion less likely.

2. What do the two headers in export.php do?
- Content-Type tells the browser that the file is CSV.
- Content-Disposition tells the browser to download the file with a filename.
3. Why does delete.php use basename() before unlink()?

basename() removes directory paths from the filename. It prevents users from trying to delete files outside the uploads folder.

4. What does fputcsv do for a value that contains a comma?

fputcsv() puts the value in the correct CSV format, using quotes when needed. This keeps the comma inside one cell instead of separating it into two columns.

## Task 6: Upload
Test	Result
Normal PNG	Upload successful. Thumbnail appears in the events list, and the file has a random name in the uploads folder.
File over 1 MB	Upload rejected with a size error. No event is saved.
fake.jpg (really text)	Upload rejected because the file is not a real image.
shell.png (really PHP)	Upload rejected because the file is not a valid image.
Delete event with poster	Event is deleted and its poster file disappears from the uploads folder.

Questions and Answers
1. Why is the real type checked with finfo and not with the file name or the browser's type?

Because the file name and browser type can be changed easily. finfo checks the actual content of the file to identify its real type.

2. Why does the file get a random name?

A random name prevents two files from having the same name. It also makes it harder for someone to guess another uploaded file's name.

3. What does .htaccess in uploads protect against?

It prevents uploaded files from being executed as PHP scripts. This helps protect the website from harmful uploaded files.

4. Which PHP settings limit upload size?

Two important settings in php.ini are:
- upload_max_filesize — maximum size of one uploaded file.
- post_max_size — maximum size of the complete POST request.

## Task 7: Attack Table
#	What I did	What happened	Code that stopped it
1	Added an event with <img src=x onerror=alert(1)> as the title.	The code appeared as normal text. No alert appeared.	e() escapes special HTML characters.
2	Opened events.php?q=<script>alert(1)</script>.	The script appeared as text in the search box. No alert appeared.	e() escapes the search value before displaying it.
3	Opened delete.php directly in the browser address bar.	The page returned 405 Method Not Allowed. No data was deleted.	POST request check.
4	Changed the hidden delete ID to abc using DevTools and submitted the form.	The application showed that the event does not exist. No data was deleted.	Integer validation and event-existence check.
5	Uploaded a 2 MB image.	The application showed a size error. Nothing was saved.	File size validation.
6	Uploaded a text file renamed to .png.	The application rejected it because it was not a real image.	finfo checks the actual file type.
7	Opened data/events.json and uploads/ in the browser.	Access to the JSON file was forbidden, and the uploads directory listing was refused.	.htaccess access protection.
8	Opened api/events.php?id=1%20OR%201=1.	The API returned a 404 JSON error.	Integer validation for the ID.