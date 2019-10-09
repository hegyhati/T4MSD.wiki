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
   <td>
   </td>
   <td>
   </td>
  </tr>
 </tbody>
<table>