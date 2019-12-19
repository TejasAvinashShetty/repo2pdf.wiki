## Ensure a unique 'pdf' directory is ready.
1. Need to check that 'pdf' directory does not already exist.
2. Then will make one if it does not exist. Otherwise, will do nothing.
3. Need to report success to the user and rest of the program. If fail raise the
'Folder not found error'

## Makes the folder and builds internal structure
1. Get inside the 'pdf' folder
2. Makes the folder. 
3. Uses the sub-folder information to build the entire internal structure.
   
----------
- make a folder "repo_name_pdf"
- Make a similar folder structure as in the repo
- Use wkhtml2pdf to make the pdfs from each file
- save the resulting  pdf file in a simlar way as it's original avatar
"i.e. in the same relative path as the original code file but in the
 path begining from 'repo_name_pdf' instead of 'repo_name'"
-1. Accept the data from path_maker.
 0. Make a folder 'pdf' (make only if it does not already exist.)
    and do all saving of pdfs in 'pdf'
 1. Folder_structure_maker using repo_folder_levelled_dict
 2. Interface to wkhtml2pdf (accept url, path to pdf, name of pdf)
    to produce pdf
 3. Use the above interface
     - to supply url from 'repository_member_path_list'
     - manufacture path to pdf and name from 'repository_member_path_list'
       for example setup.py ---> setup_py.pdf
     - give both of these as above to the interface and we are done

--------
Back to [Home](https://github.com/TejasAvinashShetty/repo2pdf/wiki)