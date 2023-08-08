
shiny::runApp()
Loading required package: shiny
Error in parse(file, keep.source = FALSE, srcfile = src, encoding = enc) : 
  /mnt/app.R:760:1: unexpected symbol
759: 
760: shinyApp
     ^
Error in sourceUTF8(fullpath, envir = new.env(parent = sharedEnv)) : 
  Error sourcing /mnt/app.R







server <- function(input, output, session) {

    # ... [Your other server code here] ...

    reactive_data <- reactive({
        # Read and process the data as you currently do
        log_df <- fread(paste0(app_dir,'/',log_file), colClasses='character', na.strings = c('', NA, 'NA'))
        # ... rest of your data processing ...

        # Now, filter based on the search input if it's not empty
        if (input$search_input != "") {
            log_df <- log_df %>%
                dplyr::filter(stringr::str_detect(CROP, regex(input$search_input, ignore_case = TRUE)) |
                              stringr::str_detect(questioncode, regex(input$search_input, ignore_case = TRUE)))
        }

        log_df
    })

    output$usage_log <- renderDataTable({
        reactive_data()
    })
    
    # ... [Rest of your server code] ...
}
