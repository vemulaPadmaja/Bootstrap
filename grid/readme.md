#### GRID ####

    - It is used to arrange the elemnents in rows and columns inside a container

    - Usually grid can divide mostly 12 columns in 1 row inside a container and we can reduce the columns division based on our design
    - basically we can merge 2 columns to make 6 columns in a row or 2 columns by merging 6 columns to one etc or we can merge all 12 columns to make one

### how to create grid  ####

    -- Need to use container div and inside that we need to create rows using row class and inside row div need to create col div

        class name for column is : col-sm  (sm means one of breakpoint in grid system)
        
        if you want 1 column : col-sm-1  (means it is not merging 12 columns, it is creating only 1      column out of 12)  ---- To get 12 columns we need to create 12 col-sm-1 class divs in row div
            Note : If we create 13th column in a row div then that col div will go to next line
        
        if you want to merge only 3 columns then the class is "col-sm-3" and need to create 9 col separetely in row div

#####  Grid system breakpoints  #####

    -- grid system has 5 breakpoints

        1. extra small (auto (<576px>))  -> class name 'col'
        2. small    (540px (>= 576px))   -> class name 'col-sm'
        3. medium   (720px (>=768px))    -> class name 'col-md'
        4. large     (960px (>=992px))   -> class name 'col-lg'
        5. extra large   (1140px (>=1200px))  -> class name 'col-xl'

##### column order in Grid ####

    -- We can rearrange the columns using order class and it will make first div to place as last div etc..
    -- We have 2 inbuilt order classes : 
            order-first : it will make that div to d be shown as first column in a row
            order-last : it will make that div to be shown as last column in a row
            order-md-first
            order-md-last   
            Note: it will applicable for all break points
    -- We can order the columns using numbers (but we need specify the numbers to all divs)
            order-<number> --> (starts from 0)
    -- we can order the columns to different breakppoints with number (means if screen comes or breaks to medium then that div which we mention this class will be place with the respective number position and same goes for all breakpoints)
            order-md-<num>
            order-xl-<num>
            order-lg-<num>
            order-sm-<num>

### Offset column ###

    -- it means leaving few columns based on offset number and the remaining cols in row will move to next or new line

    syntax : 
    offset-<num>
    offset-<breakpoint>-<num>

### Nesting a row in a cloumns ###

    -- We can create a row in a columns and that row again will have 12 columns
    syntax : just need to create row class along with column class in main column class

    
