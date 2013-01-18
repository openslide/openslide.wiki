Setting up your system
----------------------

You will need a Linux system, PyYAML, xdelta3, jpegtran (from libjpeg), and a Git checkout of OpenSlide.  You may also want Valgrind and gcov.  If you have a solid-state disk, you will probably want to use it.

Download the test data:  *(Caution: 20+ GB)*

    rsync -aP rsync://openslide.cs.cmu.edu/openslide-testdata/ openslide-testdata

Unpack the test data:

     cd openslide/test
     ./driver initialize ../../openslide-testdata


Running test cases
------------------

    ./driver run

To run a subset of the test cases, you can use a glob pattern:

    ./driver run 'mirax*'

You can also run the test cases under Valgrind.  This will catch memory leaks, invalid memory accesses, double frees, etc.  It is also very slow.

    ./driver valgrind

To generate a test coverage report:

    ./driver coverage out.txt


Adding new slides
-----------------

This should only be necessary when adding new slide formats or variants.

Select the smallest appropriate slide file from openslide-testdata, add it to `test/cases/slides.yaml`, and rerun `./driver initialize`.

Each slide should have a successful test case that declares `properties: {openslide.quickhash-1: <value>}`.  This will detect inadvertent changes to the quickhash definition.

Creating new test cases
-----------------------

First, choose a slide and create a skeleton test case for it:

    ./driver create name-of-test-case Mirax/CMU-1.zip
    cd cases/name-of-test-case

Edit the slide file(s):

    hexedit slide/CMU-1/Index.dat

Test that your edits produced the desired results:

    ../../try_open slide/CMU-1.mrxs

Edit the test metadata:

    vi config.yaml

If the slide should open successfully, change `success` to `true`.  Otherwise, set `error` to a regular expression matching the error string that should be returned by `openslide_get_error()` after `openslide_open()` returns.

Pack the test:

    cd ../..
    ./driver pack name-of-test-case

This will generate binary diffs of the modified slide file(s).

Finally, commit files to Git:
* `test/cases/name-of-test-case/config.yaml`
* `test/cases/name-of-test-case/*.xdelta`
* `test/cases/name-of-test-case/*.whiteout`

### Tips

* **Before checking in new tests, make sure the committed files are small.**  Once a large file is added to the repository, it cannot be removed!  If xdelta is producing large diffs, you may need to generate the test case programmatically.  See `hamamatsu-vms-jpeg-restart-none` for an example.
* Try to follow the existing naming convention for tests.
* Try to use an anchored regular expression in `error`.  If you must use a vague regex, add a comment explaining why.
* If your `error` regex has metacharacters in it, you may need to wrap it in single or double quotes.
* If you are creating many test cases, you may find the shell functions in `misc/bulk-testcase-helper.sh` useful.