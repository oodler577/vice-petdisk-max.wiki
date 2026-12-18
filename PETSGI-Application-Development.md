# PETSGI application development

[PETSGI framework](https://github.com/oodler577/p5-PETSGI) serves program/data resources over shared-hosting Perl CGI. Start with its [wiki](https://github.com/oodler577/p5-PETSGI/wiki) and [conference disk](https://github.com/oodler577/p5-PETSGI/wiki/Conference-Disk). This emulator is complementary tooling; it does not need any special client PRG to fetch resources.

## Progressive development/rehearsal

1. List the network disk and fetch HELLO: prove directory, length and binary range reads.
2. Fetch NOW twice: prove dynamic server-side generated BASIC, not merely a static download.
3. Run PCCDEMO: exercise a native 40-column interactive program.
4. Next: test transitions between separate server-generated PET pages with menu highlighting and cursor selection, using ordinary filenames as route selectors.
5. Next: add typed input and a safe mechanism for application submission, with the actual firmware write protocol tested separately.
6. Goal: PET 4032 version of Santa's Good List, reusing PETSGI::App::Santa's SQLite data model and review semantics. The PET 40-column presentation and disk transport will differ from the X16 serialcard UI. Do not claim the PET Santa app is implemented until the relevant steps are verified.

## Deploy an app

Use CGI::Tiny with PETSGI::Binding::PETdiskMax and PETSGI::Target::PET40.
The server response is a tokenized BASIC PRG (or an existing PRG). The
application logic uses PETSGI::Application resources and views, optionally
a materializer to keep a generated payload consistent across length/range
requests. A CGI endpoint can be mapped to a virtual network drive by editing
PETDISK.CFG and restarting the emulator. For the example:

    10,89.40.31.51/cgi-bin/pet40/petdisk-max/conference.cgi

Keep routes short and platform-compatible. Preserve the common application
logic but use the platform-specific BASIC compiler or renderer. A PET program
that loads a separate result page can give a much richer user experience
than a simple disk directory. Avoid mutating the database as a side effect
of HTTP GET/STAT: device retries and range reads may repeat.

For agent-assisted development, consult PETSGI's AGENTS.md and its manual
PODs on keywords, extensibility, deployment and agentic development.
