# Public Icon Assets

This directory holds the local image assets used by the profile README's technology tables and contact buttons.

```text
public/
|-- icons-Programming/
|   |-- bash.png
|   |-- c.png
|   |-- cplusplus.png
|   |-- css3.png
|   |-- go.png
|   |-- html5.png
|   |-- java.png
|   |-- javascript.png
|   |-- python.png
|   |-- ruby.png
|   |-- sql.png
|   `-- typescript.png
|-- icons-Cloud-Tools/
|   |-- astro.png
|   |-- azure.png
|   |-- bootstrap.png
|   |-- googlecloud.png
|   |-- kubernetes.png
|   |-- nextjs.png
|   |-- nodejs.png
|   |-- openshift.png
|   |-- rails.png
|   |-- react.png
|   |-- resend.png
|   `-- tailwindcss.png
|-- icons-AI-Frameworks-Tools/
|   |-- caveman.png
|   |-- context-mode.png
|   |-- google-antigravity.png
|   |-- graphify.png
|   |-- hermes.png
|   |-- langchain.png
|   |-- langchaindeepagents.png
|   |-- langgraph.png
|   |-- langsmith.png
|   |-- nvidia-nim.png
|   |-- ollama.png
|   `-- tensorflow.png
|-- icons-Dev-Tools-Systems/
    |-- adobe-c-cloud.png
    |-- anaconda.png
    |-- cloudflare.png
    |-- docker.png
    |-- git.png
    |-- graphql.png
    |-- jira.png
    |-- k9s.png
    |-- linux.png
    |-- microsoft-access.png
    |-- miniconda.png
    |-- mongodb.png
    |-- mysql.png
    |-- postman.png
    |-- powershell.png
    |-- spec-kit.png
    |-- vercel.png
    |-- vscode.png
`-- icons-Contact-Me/
    |-- button-gmail.svg
    |-- button-linkcluster.svg
    |-- button-linkedin.svg
    `-- button-web-portfolio.svg
```

## Contact Buttons in the GitHub README

GitHub strips inline styles from README HTML, so contact links use self-contained SVG button images rather than styled anchors. Each `button-*.svg` embeds its PNG logo at four times its displayed size, together with the button background and label.

Wrap each button image in its destination link and keep the group in a centered paragraph. Keep the buttons in the same order as this example:

```html
<p align="center">
    <a href="https://www.linkedin.com/in/ckusf04/" target="_blank" rel="noreferrer"><img src="src/public/icons-Contact-Me/button-linkedin.svg" alt="LinkedIn" /></a>
    <a href="https://ckouznetsov.vercel.app/" target="_blank" rel="noreferrer"><img src="src/public/icons-Contact-Me/button-web-portfolio.svg" alt="Web Portfolio" /></a>
    <a href="https://ckouznetsov-linkcluster.vercel.app/" target="_blank" rel="noreferrer"><img src="src/public/icons-Contact-Me/button-linkcluster.svg" alt="ProLink Cluster" /></a>
    <a href="mailto:c.kuzy92@gmail.com"><img src="src/public/icons-Contact-Me/button-gmail.svg" alt="Gmail" /></a>
</p>
```

Keep the button SVG assets committed with the root README. Each asset is self-contained and does not rely on GitHub loading a separate PNG from within an SVG or applying inline CSS.