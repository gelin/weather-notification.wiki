Successes
=========

Update after click to weather
-----------------------------

1. Open application
2. Click weather
3. Progress icon on activity title appears
4. The weather is updated
5. Progress icon on activity title disappears

Failures
========

Broken network connection
-------------------------

Network connection is available, but Google's API is not accessible.

1. Open application
2. Click weather
3. Progress icon on activity title appears
4. Toast with error message appears
5. Weather is not changed
6. Progress icon on activity title disappears

Invalid manual location
-----------------------

1. Open application
2. Select manual location "лондон"
3. Click weather
4. Progress icon on activity title appears
5. Toast about unknown weather appears
6. Weather is set to unknown
7. Progress icon on activity title disappears

No network connection
---------------------

1. Open application
2. Click weather
3. Toast with network connection message appears
4. Weather is not changed
