# Media object #

##### Available only for bootstrap 4 #####

    - This is used to create a image and a content beside the image as comments in youtube where it will show thier profile picture and comment

    -- This feature uses below classes
        media -> this class is one div for image (img tag) and media-body class
        media-body -> this class is used to write content along side of image

##### Nesting #####

    -- Creating media object entire div inside the 'media-body' class and it is used in comments where if any person reply to the comment in youtube or other channels

### Note: This classes are depricated in bootstrap 5 and using flex to create replica of media object ###

    -- <div class="d-flex">
        <div class="flex-shrink-0">
            <img src="..." alt="...">
        </div>
        <div class="flex-grow-1 ms-3">
            This is some content from a media component. You can replace this with any content and adjust it as needed.
        </div>
        </div>

