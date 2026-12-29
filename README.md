# NewsMonkey — News Reader

React application for browsing news by category, including business, entertainment, health, science, sports and technology. The interface uses React Router, infinite scrolling and a loading bar.

## Project structure

- `public/` — Static assets
- `src/` — Application source

## Run locally

Install Node.js and npm. Use the repository's existing lockfiles and configure any required services before starting.


```bash
git clone https://github.com/sumitkshatrya/News-fatch-fronntend.git
cd News-fatch-fronntend
```
### Application


```bash
npm install
npm start
```
Available checks: `npm run build`, `npm run test`.

## Technology

`react` · `react-router-dom` · `react-scripts`

## Verification

Navigate between categories and check loading, empty and error states. News retrieval depends on the configured API; review `src/components/News` before supplying credentials.

The commands above are defined by the repository. Build and runtime results should be checked in the target environment before deployment.

## Maintenance

Keep changes focused, document configuration requirements, and follow the [commit and review conventions](https://github.com/sumitkshatrya/sumitkshatrya/blob/main/CONTRIBUTING.md). Report reproducible bugs through the repository's issue tracker without including credentials or personal data.
