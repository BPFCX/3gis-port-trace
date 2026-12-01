# 3-GIS Port Trace Viewer V2

Static HTML viewer for the Fibreport trace API (mapServiceId 106). Supports separate 3-GIS and ArcGIS tokens, provisional line diagrams, returned geometry, and JSON import/export.

## Deploy
Create an approved GitHub repository named `3gis-port-trace`. Upload these files to the main branch. In Settings > Pages select Deploy from a branch, main, / (root), and Save. Open the published site.

## Usage
Enter the 3-GIS API token at runtime and select the authentication method used by your API client. Enter a Fiberport threegisid (GUID), then Run trace. Optional numeric port lookup uses an equipment IPID and separate ArcGIS token.

## Security and limitations
Obtain corporate approval before publishing internal endpoint details or code. Never commit tokens or actual trace responses. GitHub Pages does not automatically bypass CORS. If the same request works in Postman but fails here, inspect browser Console and Network (including OPTIONS); the API may need to allow the Pages origin and authorization header. The line diagram is provisional until validated against a real trace response. Leaflet loads from a public CDN; the optional OpenStreetMap basemap makes external tile requests and should remain off for sensitive network data. No live API test has been performed.
