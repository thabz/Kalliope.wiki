Undersøgelse af hvorvidt vi skal udelade indentering i vores JSON.

Bruger `mueller1833a0.json` som test-data.

```
-rw-r--r--  1 jec  1001   18817 17 Aug 13:37 d-compact-gzip.json.gz
-rw-r--r--  1 jec  1001   52893 17 Aug 13:36 d-compact.json
-rw-r--r--  1 jec  1001   20461 17 Aug 13:37 d-spaces-gzip.json.gz
-rw-r--r--  1 jec  1001  104757 17 Aug 13:35 d-spaces.json
```

hvor `compact` er uden indentering og `spaces` er med indentering. Konklusion, hvis vi overfører JSON gzippet koster det kun 8% mere at have indenteret JSON.