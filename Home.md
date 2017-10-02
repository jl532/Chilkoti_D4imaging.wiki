Welcome to the Chilkoti D4 automated imaging wiki!

Current To Do:
- **Develop Image Processing Workflow**... connect Array ID to Antibody Spot ID... identify if spots can't be found... estimate spot placement for blanks... Average intensity and report it... generate standard curves... compare generation of standard curves with concentration estimates against more assays
- **Build software for lab use**... add UI for input information about assay (# detection spots, # capture spots, # of run arrays vs # of standard Arrays, orientation of and type of Arrays)... work to validate software in comparison to Genepix and Origin following Manav/Jay's validation technique of building standard curves and testing to see which technique is more accurate; need to design experiment for full validation

Backlog:
- **Improve Array ID**... The current algorithm, pattern matching, takes 1-2 minutes to process the whole image. Current leads say we can use feature detection rather than pattern matching. Manav is head on this
- **Final Product Development**... work with Faris to integrate software with Raspberry Pi and Arducam... build prototype final device... build minimum viable product... give to lab to beta test
- **Make software package-independent**... code our own dependencies so we don't need to worry about version requirements. re-write opencv stuff if needed