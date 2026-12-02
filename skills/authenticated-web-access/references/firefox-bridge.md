# Firefox extension cookie source

Use this route to read cookies while Firefox remains open

- The local extension and native host must already be installed and connected
- Load `/home/orestes/.local/lib/firefox-cookie-bridge/client.py` inside the process that will make the authenticated HTTP request
- Use `$XDG_RUNTIME_DIR/omp-firefox-cookies.sock` as the socket path
- Call `cookie_stores(socket_path)` to inspect store IDs and tab IDs without reading cookie values
- Select the intended store, first-party domain, and partition context before requesting cookies
    - `partition_top_level_site=None` selects unpartitioned cookies only
    - A top-level site string selects that partition only
    - Do not combine stores or partitions
- Call `cookie_metadata(socket_path, url, store_id, first_party_domain, partition_top_level_site)` to inspect relevant cookie names and attributes without transferring values from Firefox
- Establish the required cookie names from request evidence
- Call `get_cookies(socket_path, url, store_id, first_party_domain, partition_top_level_site, names)` to retrieve only those names for the approved HTTPS URL
- Preserve returned domain, path, secure, expiry, and context fields when constructing the HTTP client's cookie jar
- Keep returned values inside that requesting process and follow the core skill's request and verification procedure
- If the bridge is unavailable, report that boundary rather than launching or reconfiguring Firefox
