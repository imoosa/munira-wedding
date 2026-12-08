# Cherry Blossom Wedding Invitation

This is the standalone static website, including all images, fonts, JavaScript and the downloadable invitation PDF.

## Deploy on Render
1. Create a repository in GitHub (private is fine) and upload the contents of this package, preserving the dist folder.
2. Sign into https://dashboard.render.com and connect your Git provider.
3. Select New > Static Site and choose the repository.
4. Name: cherry-blossom-wedding-2027 (or another available name).
5. Branch: main (or the branch containing the files).
6. Root Directory: leave blank.
7. Build Command: echo "Static invitation ready"
8. Publish Directory: dist
9. Deploy. Render assigns the actual public onrender.com URL.

Alternatively use Render's Blueprint deployment and the supplied render.yaml.
No database, environment variables, runtime or start command is needed.

The deployed invitation is public. Share the generated URL only when the invitation is ready for guests.
