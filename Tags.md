# Introduction
Tags are file labels for the testbank, and serve as the majority (if not all) of the metadata associated with an exam. They can be grouped together into a named group, and can be created by admins to be assigned to files.

This system will allow us to better index the testbank we currently have, and allow searching for exams to be much easier.

Tags assigned should result in consistent testbank file naming.

# Proposed Tags and Tag Groups

## Proposed Tag Groups + Corresponding Tags
 * `class`: 7-8 character class name for UMD.
   * Example: CMSC131
 * `year`: 4 digit year of the exam.
   * Example: 2013
 * `semester`: the semester/season that the exam took place in.
   * Fixed input set:
     * Fall
     * Spring
     * Summer
     * Winter
 * `professor_last_name`: the last name of the professor who taught this particular exam's class
    * Example: Silio
 * `professor_file_name`: the first name of the professor who taught this particular exam's class
    * Example: Charles
 * `exam_type`: the type of exam
    * Fixed input set:
      * Midterm
      * Final
      * Quiz
 * `exam_number`: the exam number
    * Example: 1
 * `exam_contains`: what kind of information does the exam contain?
    * Fixed input set:
      * Questions
      * Solutions
 * `copy_number`: copy number of an exam. Some people may upload multiple versions of the same exam.
    * Example: 1
 * `file_type`: correct file extension (and file type) of the exam
    * Example:
      * pdf
      * doc
      * jpg

## Proposed Tag Group Filename Rendering
At present, this is how the file would look like:

    {class}_{year}_{semester}_x_{exam_info}_{copy_number}.{file_type}

`exam_info` implementation

    exam_info = ""
    if exam_type exists:
        exam_info += exam_type
    else:
        exam_info += "Exam"
    if exam_number exists:
        exam_info += exam_number
    if exam_contains exists and is not empty:
        if "Question" in exam_contains:
            if "Solution" in exam_contains:
                exam_info += "WithSolutions"
            else:
                exam_info += "QuestionsOnly"
        else:
            if "Solution" in exam_contains:
                exam_info += "SolutionsOnly"
            else:
                # Exams that don't have solutions or questions... whaaaaaat.
                # This is probably an untagged exam that needs tagging.
                # User/moderator should be warned about this and be offered to
                # correct this problem.
                # 
                # For now, do nothing.
                pass

Although it seems like all fields are used, there are cases where some tags are not used at all in the filename, and are merely for classification purposes only. (For instance, whether the document has highlightable text or not!)

# Implementation
Tag groups can be implemented in two ways (and possibly more):

 * Tag groups are stored separately, but reference tags. Likewise, tags back reference their tag groups, if they have a group that exists.
   * The current tag groups (and corresponding example tags) are based on this kind of implementation.
 * Tag groups are simply tags themselves! Each tag has a `child` list of tags - if this list has elements, then the current tag is considered to be a "tag group" of the children tags.
   * This is essentially a graph structure, which might be pretty interesting (and probably tricky) to implement!
   * To make things easier, this should probably be a directed acyclic graph (DAG) so that nothing weird happens.
   * The tag groups above (adapted for the first implementation option) can still work with this implementation.
   * However, the tag groups above may also be adapted to be more efficient for this graph-based implementation.
   * Subgroups are also possible in this implementation!

# Example

## Filename
ENEE140_2010_Fall_Silio_Midterm1WithSolutions_1.pdf

## Tags (separated by comma):
* ENEE140
* 2010
* Fall
* Silio
* Midterm
* 1 (Exam number group)
* Solutions
* Questions
* 1 (Copy number group)
* pdf

## Grouped Tags:
(formatted as GROUP_NAME:TAGS_SEPARATED_BY_COMMAS)

* class: ENEE140
* year: 2010
* semester: Fall
* professor_last_name: Silio
* exam_type: Midterm
* exam_number: 1
* exam_contains:
  * solutions
  * questions
* copy_number: 1
* file_type: pdf