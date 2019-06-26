`<h3><a id="user-content-getting--creating-projects" class="anchor" aria-hidden="true" href="#getting--creating-projects"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Getting &amp; Creating Projects</h3><table>
<thead>
<tr>
<th>Command</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>git init</code></td>
<td>Initialize a local Git repository</td>
</tr>
<tr>
<td><code>git clone ssh://git@github.com/[username]/[repository-name].git</code></td>
<td>Create a local copy of a remote repository</td>
</tr>
</tbody>
</table><h3><a id="user-content-basic-snapshotting" class="anchor" aria-hidden="true" href="#basic-snapshotting"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Basic Snapshotting</h3><table>
<thead>
<tr>
<th>Command</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>git status</code></td>
<td>Check status</td>
</tr>
<tr>
<td><code>git add [file-name.txt]</code></td>
<td>Add a file to the staging area</td>
</tr>
<tr>
<td><code>git add -A</code></td>
<td>Add all new and changed files to the staging area</td>
</tr>
<tr>
<td><code>git commit -m "[commit message]"</code></td>
<td>Commit changes</td>
</tr>
<tr>
<td><code>git rm -r [file-name.txt]</code></td>
<td>Remove a file (or folder)</td>
</tr>
</tbody>
</table><h3><a id="user-content-branching--merging" class="anchor" aria-hidden="true" href="#branching--merging"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Branching &amp; Merging</h3><table class="">
<thead>
<tr>
<th>Command</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>git branch</code></td>
<td>List branches (the asterisk denotes the current branch)</td>
</tr>
<tr>
<td><code>git branch -a</code></td>
<td>List all branches (local and remote)</td>
</tr>
<tr>
<td><code>git branch [branch name]</code></td>
<td>Create a new branch</td>
</tr>
<tr>
<td><code>git branch -d [branch name]</code></td>
<td>Delete a branch</td>
</tr>
<tr>
<td><code>git push origin --delete [branch name]</code></td>
<td>Delete a remote branch</td>
</tr>
<tr>
<td><code>git checkout -b [branch name]</code></td>
<td>Create a new branch and switch to it</td>
</tr>
<tr>
<td><code>git checkout -b [branch name] origin/[branch name]</code></td>
<td>Clone a remote branch and switch to it</td>
</tr>
<tr>
<td><code>git checkout [branch name]</code></td>
<td>Switch to a branch</td>
</tr>
<tr>
<td><code>git checkout -</code></td>
<td>Switch to the branch last checked out</td>
</tr>
<tr>
<td><code>git checkout -- [file-name.txt]</code></td>
<td>Discard changes to a file</td>
</tr>
<tr>
<td><code>git merge [branch name]</code></td>
<td>Merge a branch into the active branch</td>
</tr>
<tr>
<td><code>git merge [source branch] [target branch]</code></td>
<td>Merge a branch into a target branch</td>
</tr>
<tr>
<td><code>git stash</code></td>
<td>Stash changes in a dirty working directory</td>
</tr>
<tr>
<td><code>git stash clear</code></td>
<td>Remove all stashed entries</td>
</tr>
</tbody>
</table><h3><a id="user-content-sharing--updating-projects" class="anchor" aria-hidden="true" href="#sharing--updating-projects"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Sharing &amp; Updating Projects</h3><table>
<thead>
<tr>
<th>Command</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>git push origin [branch name]</code></td>
<td>Push a branch to your remote repository</td>
</tr>
<tr>
<td><code>git push -u origin [branch name]</code></td>
<td>Push changes to remote repository (and remember the branch)</td>
</tr>
<tr>
<td><code>git push</code></td>
<td>Push changes to remote repository (remembered branch)</td>
</tr>
<tr>
<td><code>git push origin --delete [branch name]</code></td>
<td>Delete a remote branch</td>
</tr>
<tr>
<td><code>git pull</code></td>
<td>Update local repository to the newest commit</td>
</tr>
<tr>
<td><code>git pull origin [branch name]</code></td>
<td>Pull changes from remote repository</td>
</tr>
<tr>
<td><code>git remote add origin ssh://git@github.com/[username]/[repository-name].git</code></td>
<td>Add a remote repository</td>
</tr>
<tr>
<td><code>git remote set-url origin ssh://git@github.com/[username]/[repository-name].git</code></td>
<td>Set a repository's origin branch to SSH</td>
</tr>
</tbody>
</table><h3><a id="user-content-inspection--comparison" class="anchor" aria-hidden="true" href="#inspection--comparison"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Inspection &amp; Comparison</h3><table>
<thead>
<tr>
<th>Command</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>git log</code></td>
<td>View changes</td>
</tr>
<tr>
<td><code>git log --summary</code></td>
<td>View changes (detailed)</td>
</tr>
<tr>
<td><code>git diff [source branch] [target branch]</code></td>
<td>Preview changes before merging</td>
</tr>
</tbody>
</table>`