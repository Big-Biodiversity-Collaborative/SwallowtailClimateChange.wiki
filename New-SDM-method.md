# A New SDM Method

So you want to implement a new species distribution model that we do not have yet. How would one go about doing this without trying to wade through the entirety of the codebase?

## Two parts

There are only two things that you need to do in order to get this started:

1. Make a function that will run the SDM
2. Make a script that calls that function

"Well, when you put it that way...I still don't know what to do."

Fair. We'll go into more detail. The important thing is that you can't really break anything, at least not permanently. When doing this, I would not recommend starting from scratch. Rather, the instructions below use a copy-paste-update approach. 

### A new function

1. Clone this repository so you have a copy on your computer (or pull latest if you already have a copy).
2. Open the file functions/run_glm.R.
3. Save As... and replace "glm" with a brief name (acronym) of the species distribution modeling method to use. For example, if you were to use a generalized additive model, you would rename the file run_gam.R. Make sure you save it in the functions folder.
4. Review the function and only change what you need to change.
    1. Note the arguments that are defined in the function call. For `run_glm()`, there are two arguments: `full_data` and `verbose`. The last one, `verbose` has a default value of `TRUE`, which means users do not need to specify a value when calling this function, as long as they are OK with `verbose = TRUE`.
    2. The function starts by defining the `method_name` variable, which is used for messaging and file naming. You will want to update `method_name` as appropriate.
    3. Next, the function loads libraries with the `require()` function. You may need to update which libraries are loaded based on the SDM method you are implementing. You will most likely need at least the dplyr and dismo libraries. The line starts with the fairly unpleasant `if (!all(unlist(lapply(X...`. The only thing you would need to change would be to add any additional libraries to the character vector called `dependencies`.
    4. Following the library loading, there is a series of data checks to make sure the data.frame passed to the `data` argument has the right columns. This section should not need to change.
    5. Next is the segmentation of the data into a training set (usually 80% of the data) and a testing set (20%). This also should not need to change.
    6. The method itself is implemented next, on the line starting `model_fit <- stats::glm`. This is where you would be doing the significant revisions to the function actually called to run the model. Change `stats::glm` and pass any arguments that are required for the method you are using.
    7. Now go back to the very start of the file and update the documentation section (the lines starting with `#'`). Be sure to update with the name of the method you are implementing and if there are any additional parameters that can be passed or are required for the function you wrote.
5. Save the file and the next step will be to test the function.

### A new script

1. Open the file templates/template-SDM-glm.R.
2. Save As... and replace "glm" with the name of the species distribution modeling method to use. For example, if you were to use a generalized additive model, you would rename the file test-SDM-gam.R. Note for now we are using "test" instead of "template" at the start of the file, because we know that it is not yet ready for prime time. Make sure you save it in the templates folder.
3. For testing purposes, we will explicitly set the values for `genus` and `species`. Update those two variables to be "Papilio" and "rumiko", respectively.
4. You will want to update the value in the `sdm_method` to match the method you are using. Here we use a short name, like "glm" or "maxent-notune" with no spaces or funny characters. Dashes and numbers or OK. This is going to be used in file names.
5. The only thing additional thing you will need to do is to update the call to the function you just wrote. This means changing the line that starts `model_result <- run_glm(...`, replacing `run_glm` with the name of the model you created in the "A new function" step, above.
6. Make sure you save your file.
7. Do another check in the comments and make sure you update them as appropriate (i.e. _none_ of your comments should reference a generalized linear model or a GLM).

Time for testing. The best way to do this is to clear out your workspace (I use `rm(list = ls())`, but that is pretty draconian) then step through your test script (e.g. test-SDM-gam.R), running each line one at a time. Ideally it should run without errors.

## What kind of world do you live in?

Ha! No errors? Right.

Most likely, when you tried to run your new function, some error pops up. This is part of the "fun" of writing new functions - they rarely work right off the bat. The way I debug functions is to basically treat them like any other script I write. The first thing you will need to do is make sure all those arguments the function requires (in our case, probably `full_data` and `verbose`) are loaded into memory. If you already ran your test script up to this point, we know that we already have a `full_data` object with all the right columns in memory. You can head to the console and type `verbose <- TRUE` to make sure there is a `verbose` object in memory. You'll also want to set the value of the `function_name` variable, i.e. run something like `function_name <- "run_gam"`.

Now, just like you did with your test-SDM script, step through the function, line by line, running each line _after_ the function definition line (start on the line defining `method_name`). Use this process to identify where, exactly, the error in your function occurs. If you can fix it, awesome! If you get stuck, drop a comment in the function script that starts `# TODO:` and has an explanation of the error. _Then_ make a new issue on GitHub with a brief title of the problem (e.g. "GAM SDM function throws "Error in eval(predvars..." and in the description of the issue, @ Jeff or Erin (i.e. somewhere in the description, include "@jcoliver" or "@ezylstra"). This will send notifications for us to take a look at the files.

## Prime time

Once the function works, you are ready to rename your test file to be a templates. I.e. if your file was called templates/test-SDM-gam.R, you should rename it to templates/template-SDM-gam.R. At this point, the next steps are to update other steps in the workflow (predicting distributions, creating maps), but that warrants a separate dive.