Weekly things;

<table>
 <thead>
  <tr>
   <td> Week </td>
   <td> Topic </td>
   <td> New software features </td>
   <td> Additional new features </td>
  </tr>
 </thead>
 <tbody>
  <tr>
   <td> 1 </td> <td> Introduction </td>
   <td> Basic command line directory browser, creator with commands 
    <ul>
     <li><code>ls</code></li>
     <li><code>mkdir DIRNAME</code></li>
     <li><code>cd DIRNAME</code></li>
     <li><code>cd ..</code></li>
    </ul>
    No checks of any sort are needed.
   </td>
   <td> Forming groups of 3 </td>
  </tr>
  <tr>
   <td> 2 </td> <td> [[Git help]] Basics </td>
   <td> 
    <ol>
     <li>Do everything there first  → </li>
     <li>Create an issue for performing checks, whether the DIRNAME exists or not, and give an error message if not.</li>
     <li>Create a similar issue for checking if the command is valid</li>
     <li>Create a similar issue to check if we want to navigate to the parent of the root directory</li>
     <li>Assign a team member to each of these issues</li>
     <li>Solve the issues <u>separately</u> Close the issues, preferably with a commit message</li>
    </ol>
   </td>
   <td>
    <ol>
     <li>Register to GitHub, and extend the group description on moodle with github id</li>
     <li>Accept the invitation to the created Github team</li>
     <li>Create a <code>.gitignore</code> for the software</li>
     <li>commit and push the codebase to the created repo</li>
    </ol>
   </td>
  </tr>
  <tr>
   <td> 3 </td> <td> [[CircleCI]] </td>
   <td> 
    <ol>
     <li>Do everything there first  → </li>
     <li>Extend the terminal capabilities with the `rm DIRNAME` and `rm -rf DIRNAME` commands, which provide error messages if the directory does not exist, or is not empty in the former case.</li>
    </ol>
   </td>
   <td>
    <ol>
     <li>Register to CircleCI and connect it to your Github repository</li>
     <li>Create a basic config file, where:
      <ul>
       <li>A job builds the software, and artifacts the binary.</li>
       <li>One, or several other jobs run some basic input/output tests with diff</li>
       <li>You may do the above on different platforms, different optimization levels, etc.</li>
      </ul>
     </li>
    </ol>
   </td>
  </tr>
  <tr>
   <td> 4 </td> <td> [[Make]] </td>
   <td> 
    <ol>
     <li>Extend the terminal capabilities with a <code>touch FILENAME</code> command, that creates an empty file in the current directory. There is no purpose or content of these files yet, they only show up in the ls commands, and directories with the same name are not allowed.</li>
    </ol>
   </td>
   <td>
    <ol>
     <li>Create a Makefile for the project</li>
     <li>Modify the build CI step to use the Makefile</li>
     <li>Maintain the makefile in all future extensions</li>
    </ol>
   </td>
  </tr>
  <tr>
   <td> 5 </td> <td> [[Git help]] Advanced </td>
   <td> Extend the features of the software with the following. Make a separate branch for all of them.
    <ol>
     <li>All of the commands should work with relative and absolute paths as well. E.g., <code>cd ../whatever/foobar/</code> should work. There are new type of errors, provide appropriate error messages.</li>
     <li>The application should expect a filename as the first command line argument. This file should be a persisted version of this virtual filesystem. Upon starting the application, it should load the contents from the file, and also update it when finishing the console with the <code>exit</code> command. The application should handle bad filenames, corrupted files, and provide meaningful feedbacks. The file format is free to choose, but JSON, XML, etc. is preferred.</li>
     <li>Create an <code>echo "string" > filename</code> command, that should work as echo does, i.e., it should create/overwrite the file with <code>filename</code> and put the content <code>string</code> in it. These files should of course appear in <code>ls</code> commands for example. Also, creating a directory with the same name as a file should not be possible, also you can not <code>cd</code> into a file. These scenarios should be handled correctly with a meaningful error message.</li>
    </ol>
   </td>
   <td>
    <ol>
     <li>master branch is protected, each new feature must be developed on a separate branch</li>
     <li>if a feature is ready,create the pull request, and assign <code>hegyhati</code> as assignee</li>
     <li>if there are things missing from previous week, the first branch should be dedicated to that</li>
    </ol>
   </td>
  </tr>
  <tr>
    <td>6</td>
    <td>[[Googletest]]</td>
    <td>Implement an `mv` command, that receives two parameters. The first is a relative/absolute path to a file/directory. If the second argument is a path to an existing directory, move the file/directory of the first argument into the directory of the second argument. If the second is a non-existing node, but its parent is, then move the file/dir to that parent and rename it with that new name.</td>
    <td>Make 10 unit tests, and run them in CI.</td>
  </tr>
  <tr>
    <td>6</td>
    <td>[[Doxygen]]</td>
    <td>-</td>
    <td>
      <ol>
        <li>Extend the code (preferably headers) with Doxygen documentation for classes, functions, member data, etc. </li>
        <li>Configure your Doxygen file to your liking</li>
        <li>Generate the documentation in a CI job</li>
        <li>In the same job, publish the documentation. (Basic solution: artifact the pdf documentation, advanced: deploy the html version to GitHub Pages or any other freely hosted place.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>6</td>
    <td>[[Code Analysis]]</td>
    <td>Resolve any errors detected by the code analysis tools.</td>
    <td>
      <ol>
        <li>Add cppcheck analysis to the CI process. Any warnings and errors should fail the test.</li>
        <li>Add a memory profiling test to CI, e.g. AddressSanitizer or Valgrind. Make sure there are no memory issues.</li>
        <li>Optionally: Use Callgrind to find bottlenecks and improve performance. Create a short report of the process.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>6</td>
    <td>[[Docker]]</td>
    <td>-</td>
    <td>
      <ol>
        <li>Create separate Dockerfiles / docker images for:
         <ol>
          <li>Building the project</li>
          <li>Performing tests on the project (unit/io/memcheck/...)</li>
          <li>Generating and deploying the documentation.</li>
         </ol>
        </li>
        <li>Register to Dockerhub, and push the images there.</li>
        <li>Configure Circle CI to use these images in the workflow</li>
      </ol>
    </td>
  </tr>
 </tbody>
<table>