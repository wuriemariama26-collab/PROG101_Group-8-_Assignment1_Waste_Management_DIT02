PSEUDOCODE

Community Waste Management and Collection System

PROG101 – GROUP 8

START

REPEAT

    DISPLAY "COMMUNITY WASTE MANAGEMENT SYSTEM"

    DISPLAY "1. Community Resident"
    DISPLAY "2. Waste Collection Worker"

    INPUT user_role

    IF user_role = 1 THEN

        DISPLAY "Enter waste location"
        INPUT waste_location

        DISPLAY "Enter waste description"
        INPUT waste_description

        IF waste_location = "" OR waste_description = "" THEN
            DISPLAY "Please enter all required information"
        ELSE
            SAVE waste report
            DISPLAY "Waste report submitted successfully"
        ENDIF

    ELSE IF user_role = 2 THEN

        DISPLAY "View available waste reports"
        INPUT selected_report

        DISPLAY "Update collection status"
        INPUT collection_status

        SAVE updated status

        DISPLAY "Collection status updated successfully"

    ELSE

        DISPLAY "Invalid selection"

    ENDIF

    DISPLAY "Do you want to continue? (YES/NO)"
    INPUT choice

UNTIL choice = "NO"

DISPLAY "Thank you for using the system"

STOP
