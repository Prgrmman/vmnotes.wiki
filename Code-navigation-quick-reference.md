## Preface
This page contains useful tips and tricks for navigating large code bases. I am currently exploring the capabilities of vim and csope

## Cscope quick reference
a resource => https://courses.cs.washington.edu/courses/cse451/12sp/tutorials/tutorial_cscope.html

Generate a list of files:

` find . -name "*.c" -o -name "*.cpp" -o -name "*.h" -o -name "*.hpp" > cscope.files`

Then build a reference database:

`cscope -q -R -b -i cscope.files`

Launch cscope:

`csope -d`
