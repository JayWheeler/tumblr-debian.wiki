### Version Tags  
____  
**git clone** will clone the **master** branch of the repository by default.  The **master** branch is based on the current development version, and most likely **unstable**.  Other versions (branches or tags) can be selected in the **Branch** selection box on the [tumblr-debian](https://github.com/JayWheeler/tumblr-debian) GitHub page.  

Likewise, **docker pull** will pull (or download) the **latest** docker image.  The **latest** branch is based on the current, most stable version, not the **master** branch in the **GitHub** repository.  Older docker images can be found in the docker **[Tags](https://hub.docker.com/r/jaywheeler/tumblr/tags/)** folder.

In both repositories, the most stable version is the 3-number version tag (**0.x.x**, **1.x.x**) which ends in a **0** (0.x.**0**, 1.x.**0**).  This is intended to be a _stable base version_. Otherwise it is a _patch_ to the _latest base version_, and is intended to apply fixes and/or experimental features.  

When the fixes / features are _stable_, the _middle_ number is increased by **1** and the _last_ number is reset to **0**, indicating a _stable base version_. At the same time, the docker images are updated and new tag images with the _stable base version_ and the _latest_ versions are created.

Other GitHub source branches / tags, if available, can be selected in the **Branch** selection box.
____
The following table shows the relationship between the **tumblr** Docker _version_ tag, GitHub _branch_, and GitHub _tags_:  

<table>
  <thead>
    <tr>
      <th colspan=4>Tags</th>
    </tr>
    <tr>
      <th>tumblr-debian</th>
      <th>tumblr</th>
      <th>GitHub Branch</th>
      <th>GitHub Tag</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>0.2.1</th>
      <td>0.0.6</th>
      <td>master</td>
      <td>0.2.1</td>
    </tr>
    <tr>
      <td>0.2.2</th>
      <td>0.0.7</th>
      <td>master</td>
      <td>N/A</td>
    </tr>
  </tbody>
</table>  

**NOTES**:  
  - The GitHub **master** branch is the current development branch, and is unreliable.  

