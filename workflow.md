General flow of code is the following:

    Program startup and execution
    main.cpp -> setup.sh/setup.ps1, application.cpp

    User interaction and I/O
    main.cpp -> application.cpp -> menu.cpp -> application.cpp -> user_input.cpp -> process -> application.cpp -> user_output.cpp

    File reading
    txt/csv files -> file_input -> application.cpp

    File writing 
    application.cpp -> file_output -> txt/csv files

    Logic and processing
    application.cpp -> logic.cpp -> application.cpp

types and objects
    Error
        error_file_read
        error_file_write
        error_file_open
        error_invalid_input
        error_mismatch
        

    Machines
        Collectors: Only output
        Producers:  Input and output
        Shipment:   Input and cash output
    
    
