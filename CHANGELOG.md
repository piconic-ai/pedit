# Changelog

## [v0.8.8](https://github.com/piconic-ai/pedit/compare/v0.8.7...v0.8.8) - 2026-12-24

### Changes
- Build pedit with Go 1.27.5 and golang.org/x/net 0.64.0 by @kfly8 in https://github.com/piconic-ai/pedit/pull/566
- ci(pullfrog): review with GPT Astra, at a high effort by @kfly8 in https://github.com/piconic-ai/pedit/pull/565

## [v0.8.7](https://github.com/piconic-ai/pedit/compare/v0.8.6...v0.8.7) - 2026-12-09

### Changes
- Define design tokens for the browser editor and review embed (B0) by @kfly8 in https://github.com/piconic-ai/pedit/pull/552
- Update BarefootJS to 0.43.0 and Hono to v5 by @kfly8 in https://github.com/piconic-ai/pedit/pull/559

## [v0.8.6](https://github.com/piconic-ai/pedit/compare/v0.8.5...v0.8.6) - 2026-11-12

### Changes
- feat(serve): read complete saved comments without sharing by @kfly8 in https://github.com/piconic-ai/pedit/pull/542
- feat(serve): expose whole room state and sharing helpers by @kfly8 in https://github.com/piconic-ai/pedit/pull/543
- fix(serve): migrate to node-server v2 WebSocket support by @kfly8 in https://github.com/piconic-ai/pedit/pull/546
- test(serve): wait for concurrent acquires to reach the bin gate by @kfly8 in https://github.com/piconic-ai/pedit/pull/547

## [v0.8.5](https://github.com/piconic-ai/pedit/compare/v0.8.4...v0.8.5) - 2026-11-11

### Changes
- feat(serve): accept origins as a check function by @kfly8 in https://github.com/piconic-ai/pedit/pull/539
- feat(serve): find pedit without downloading, and choose the binary later by @kfly8 in https://github.com/piconic-ai/pedit/pull/540

## [v0.8.4](https://github.com/piconic-ai/pedit/compare/v0.8.3...v0.8.4) - 2026-11-10

### Changes
- docs: comments in the Markdown preview, and the preview benchmark by @kfly8 in https://github.com/piconic-ai/pedit/pull/519
- worker: delete an ended room's tombstone once its token is too old by @kfly8 in https://github.com/piconic-ai/pedit/pull/527
- fix(relay): sign host tokens to enforce room creation limits by @kfly8 in https://github.com/piconic-ai/pedit/pull/529

## [v0.8.3](https://github.com/piconic-ai/pedit/compare/v0.8.2...v0.8.3) - 2026-11-10

### Changes
- ci: check links between the Markdown files by @kfly8 in https://github.com/piconic-ai/pedit/pull/498
- web: comment in place of the selection by @kfly8 in https://github.com/piconic-ai/pedit/pull/497
- ci: fail the link check on Markdown files its inputs miss by @kfly8 in https://github.com/piconic-ai/pedit/pull/502
- docs: README as an invitation, guides under docs/ by @kfly8 in https://github.com/piconic-ai/pedit/pull/499
- docs: rewrite sessions.md by subsection; keep facts in one place by @kfly8 in https://github.com/piconic-ai/pedit/pull/504
- cli: say what a kept room does, not what it used to do by @kfly8 in https://github.com/piconic-ai/pedit/pull/506
- docs: self-hosting by task; relay log forensics to contributing/relay-logs.md by @kfly8 in https://github.com/piconic-ai/pedit/pull/507
- docs: move the wire protocol from CONTRIBUTING.md to docs/contributing/protocol.md by @kfly8 in https://github.com/piconic-ai/pedit/pull/509
- docs(serve): one heading per export in the README by @kfly8 in https://github.com/piconic-ai/pedit/pull/510
- web: render the Markdown preview block by block (pipeline) by @kfly8 in https://github.com/piconic-ai/pedit/pull/503
- web: keep preview blocks and re-render only changed ones by @kfly8 in https://github.com/piconic-ai/pedit/pull/505
- web: render board cards block by block and drop the old preview patch by @kfly8 in https://github.com/piconic-ai/pedit/pull/508
- web: re-parse only the edited part of a long Markdown document by @kfly8 in https://github.com/piconic-ai/pedit/pull/511
- web: follow the editor by reading only the preview blocks near its top line by @kfly8 in https://github.com/piconic-ai/pedit/pull/513
- ci: benchmark the preview on a schedule by @kfly8 in https://github.com/piconic-ai/pedit/pull/514
- web: source positions for preview blocks, rendered on demand by @kfly8 in https://github.com/piconic-ai/pedit/pull/515
- web: map a preview selection to its source range by @kfly8 in https://github.com/piconic-ai/pedit/pull/516
- web: comment on a selection in the Markdown preview by @kfly8 in https://github.com/piconic-ai/pedit/pull/517

## [v0.8.2](https://github.com/piconic-ai/pedit/compare/v0.8.1...v0.8.2) - 2026-11-09

### Changes
- Design: comments from an embedding app (#492) by @kfly8 in https://github.com/piconic-ai/pedit/pull/493
- serve: comment, reply, resolve and the comments event (#492) by @kfly8 in https://github.com/piconic-ai/pedit/pull/494
- @pedit/serve: comment, reply, resolve and the comments event (#492) by @kfly8 in https://github.com/piconic-ai/pedit/pull/495

## [v0.8.1](https://github.com/piconic-ai/pedit/compare/v0.8.0...v0.8.1) - 2026-11-08

### Changes
- Pin the review page examples at 0.8.0 by @kfly8 in https://github.com/piconic-ai/pedit/pull/485
- Design a room status and a keep change for hosts by @kfly8 in https://github.com/piconic-ai/pedit/pull/488
- Let the relay report a kept room and change its keep by @kfly8 in https://github.com/piconic-ai/pedit/pull/489
- @pedit/serve: status and keep by @kfly8 in https://github.com/piconic-ai/pedit/pull/491
- pedit serve and @pedit/serve: report a file's room and change its keep by @kfly8 in https://github.com/piconic-ai/pedit/pull/490

## [v0.8.0](https://github.com/piconic-ai/pedit/compare/v0.7.0...v0.8.0) - 2026-11-07

### Changes
- Mark the review bundle with its version, and share the reviewCSP vectors by @kfly8 in https://github.com/piconic-ai/pedit/pull/479
- Keep the release PR's version in step with its tagpr labels by @kfly8 in https://github.com/piconic-ai/pedit/pull/481
- Add the Go twin of reviewCSP for pedit doctor by @kfly8 in https://github.com/piconic-ai/pedit/pull/482
- Add pedit doctor <url>: check a review page by @kfly8 in https://github.com/piconic-ai/pedit/pull/483
- Add the integrator guide for your own review page (#235) by @kfly8 in https://github.com/piconic-ai/pedit/pull/484

## [v0.7.0](https://github.com/piconic-ai/pedit/compare/v0.6.0...v0.7.0) - 2026-11-06

### Changes
- Share the file from the serve-app sample by @kfly8 in https://github.com/piconic-ai/pedit/pull/463
- Add packages/web/src/core and move the modules that take their inputs by @kfly8 in https://github.com/piconic-ai/pedit/pull/465
- Make the core leaves take the relay, the link and the root by @kfly8 in https://github.com/piconic-ai/pedit/pull/466
- Move comments, the context menu and their components into the core by @kfly8 in https://github.com/piconic-ai/pedit/pull/467
- Open the room in the core: openRoom() takes the room half of joinRoom() by @kfly8 in https://github.com/piconic-ai/pedit/pull/468
- Keep the room's files in the core: FileSet and views by @kfly8 in https://github.com/piconic-ai/pedit/pull/469
- Mount the text editor from the core: mountTextEditor() by @kfly8 in https://github.com/piconic-ai/pedit/pull/470
- Mount comments and banners from the core, and run the core in a shadow root by @kfly8 in https://github.com/piconic-ai/pedit/pull/471
- Split the review core's CSS out of the page stylesheet by @kfly8 in https://github.com/piconic-ai/pedit/pull/472
- test(serve): wait for stream edit before closing server by @kfly8 in https://github.com/piconic-ai/pedit/pull/474
- Add @pedit/review: the <pedit-review> element and reviewCSP by @kfly8 in https://github.com/piconic-ai/pedit/pull/475
- Theme <pedit-review>: custom properties, slots, labels and parts by @kfly8 in https://github.com/piconic-ai/pedit/pull/476
- Add a sample review page, and share to it from the serve-app sample by @kfly8 in https://github.com/piconic-ai/pedit/pull/477
- Publish @pedit/review with each release by @kfly8 in https://github.com/piconic-ai/pedit/pull/478

## [v0.6.0](https://github.com/piconic-ai/pedit/compare/v0.5.4...v0.6.0) - 2026-11-06

### Changes
- Design sharing from pedit serve by @kfly8 in https://github.com/piconic-ai/pedit/pull/449
- Add an in-process peer of serve's document by @kfly8 in https://github.com/piconic-ai/pedit/pull/450
- Frame serve commands as kind 5 and check their fields by @kfly8 in https://github.com/piconic-ai/pedit/pull/451
- Share a document the session does not own (Options.Source) by @kfly8 in https://github.com/piconic-ai/pedit/pull/453
- Declare OriginsHeader once by @kfly8 in https://github.com/piconic-ai/pedit/pull/455
- Bridge awareness between a source's pages and the room by @kfly8 in https://github.com/piconic-ai/pedit/pull/454
- Share the served file in a live room from pedit serve by @kfly8 in https://github.com/piconic-ai/pedit/pull/457
- Share a kept room from pedit serve by @kfly8 in https://github.com/piconic-ai/pedit/pull/458
- fix(protocol): close freshness and resync lifecycle races by @kfly8 in https://github.com/piconic-ai/pedit/pull/459
- Resume a kept room from pedit serve in one history by @kfly8 in https://github.com/piconic-ai/pedit/pull/460
- Close a kept room and settle another history from pedit serve by @kfly8 in https://github.com/piconic-ai/pedit/pull/461
- Let @pedit/serve share, with serve version 2 commands and events by @kfly8 in https://github.com/piconic-ai/pedit/pull/462

## [v0.5.4](https://github.com/piconic-ai/pedit/compare/v0.5.3...v0.5.4) - 2026-11-05

### Changes
- Design the guest side of embedding: a review page on the app's domain by @kfly8 in https://github.com/piconic-ai/pedit/pull/432
- Design comments from comment links while the host is away by @kfly8 in https://github.com/piconic-ai/pedit/pull/434
- fix(protocol): discard frames from stopped connections by @kfly8 in https://github.com/piconic-ai/pedit/pull/436
- Admit per-room page origins on the relay by @kfly8 in https://github.com/piconic-ai/pedit/pull/437
- Serve protocol version 8 and admit commenters at the relay by @kfly8 in https://github.com/piconic-ai/pedit/pull/438
- Seal and open comment-signed kept entries (protocol v8) by @kfly8 in https://github.com/piconic-ai/pedit/pull/439
- Let comment links comment while the host is away (browser, protocol v8) by @kfly8 in https://github.com/piconic-ai/pedit/pull/440
- Host takes in comment-signed entries (Go, protocol v8) by @kfly8 in https://github.com/piconic-ai/pedit/pull/441
- Make protocol version 8 the TypeScript version too by @kfly8 in https://github.com/piconic-ai/pedit/pull/442
- Say only what the relay keeps from this link while the host is away by @kfly8 in https://github.com/piconic-ai/pedit/pull/443
- Bump the npm-minor-and-patch group in /packages with 9 updates by @dependabot[bot] in https://github.com/piconic-ai/pedit/pull/445
- Bump github.com/reearth/ygo from 1.54.0 to 1.55.0 in the go-minor-and-patch group by @dependabot[bot] in https://github.com/piconic-ai/pedit/pull/444
- Bump pullfrog/pullfrog from 0.1.102 to 0.1.111 in the actions group by @dependabot[bot] in https://github.com/piconic-ai/pedit/pull/447
- Bump @types/node from 22.20.4 to 26.6.6 in /packages by @dependabot[bot] in https://github.com/piconic-ai/pedit/pull/448

## [v0.5.3](https://github.com/piconic-ai/pedit/compare/v0.5.2...v0.5.3) - 2026-11-04

### Changes
- Run govulncheck in CI and say in SECURITY.md what users can verify by @kfly8 in https://github.com/piconic-ai/pedit/pull/426
- Wait for the edit to reach the server before testing shutdown by @kfly8 in https://github.com/piconic-ai/pedit/pull/429
- Report versions with --version --json and tell apps about updates by @kfly8 in https://github.com/piconic-ai/pedit/pull/427
- Add pedit self-update, checking releases as the install scripts do by @kfly8 in https://github.com/piconic-ai/pedit/pull/430
- Let an app opt in to installing pedit for the user from @pedit/serve by @kfly8 in https://github.com/piconic-ai/pedit/pull/431

## [v0.5.2](https://github.com/piconic-ai/pedit/compare/v0.5.1...v0.5.2) - 2026-11-04

- Let a browser choose its display name (#213) by @kfly8 in https://github.com/piconic-ai/pedit/pull/422
- Verify releases from the Sigstore bundle in the installers, pinning the tag's commit by @kfly8 in https://github.com/piconic-ai/pedit/pull/424
- Reorder the README for a first run and move session details to docs by @kfly8 in https://github.com/piconic-ai/pedit/pull/425

## [v0.5.1](https://github.com/piconic-ai/pedit/compare/v0.5.0...v0.5.1) - 2026-11-03

- Sample: depend on @pedit/serve 0.5.0 by @kfly8 in https://github.com/piconic-ai/pedit/pull/412
- Design comments from the command line (#212) by @kfly8 in https://github.com/piconic-ai/pedit/pull/414
- Report comment events as JSON and take --name (#212, #213) by @kfly8 in https://github.com/piconic-ai/pedit/pull/415
- Reach a running session with pedit comments (#212) by @kfly8 in https://github.com/piconic-ai/pedit/pull/416
- Let command line guests answer comments with a comment link (#212) by @kfly8 in https://github.com/piconic-ai/pedit/pull/417
- List the saved comments when no session runs (#212) by @kfly8 in https://github.com/piconic-ai/pedit/pull/418
- Let command line guests take part in a kept room (#212) by @kfly8 in https://github.com/piconic-ai/pedit/pull/419
- Let command line guests join canvas rooms (#212) by @kfly8 in https://github.com/piconic-ai/pedit/pull/420

## [v0.5.0](https://github.com/piconic-ai/pedit/compare/v0.4.0...v0.5.0) - 2026-11-02

- Sample: depend on the published @pedit/serve by @kfly8 in https://github.com/piconic-ai/pedit/pull/404
- Design: serve over the child's stdio, and what Windows needs by @kfly8 in https://github.com/piconic-ai/pedit/pull/406
- serve: talk to the child over stdio instead of a Unix socket by @kfly8 in https://github.com/piconic-ai/pedit/pull/407
- cmd/pedit tests: run pedit without go build by @kfly8 in https://github.com/piconic-ai/pedit/pull/408
- serve: support Windows by @kfly8 in https://github.com/piconic-ai/pedit/pull/410
- Add install.ps1 for Windows by @kfly8 in https://github.com/piconic-ai/pedit/pull/409
- Install on Windows with the short irm | iex command by @kfly8 in https://github.com/piconic-ai/pedit/pull/411

## [v0.4.0](https://github.com/piconic-ai/pedit/compare/v0.3.0...v0.4.0) - 2026-11-02

- Add pedit resume; keep --resume as an alias for one release by @kfly8 in https://github.com/piconic-ai/pedit/pull/367
- Remove the --resume and --close aliases by @kfly8 in https://github.com/piconic-ai/pedit/pull/371
- Spike: pedit serve, the file's Yjs document over a Unix socket by @kfly8 in https://github.com/piconic-ai/pedit/pull/375
- fix: preserve kept comment anchors through pruning by @kfly8 in https://github.com/piconic-ai/pedit/pull/373
- feat: keep canvas board edits while the host is away by @kfly8 in https://github.com/piconic-ai/pedit/pull/376
- Harden pedit serve and its sample app: bridge token, lock path, Windows lock release, CSP by @kfly8 in https://github.com/piconic-ai/pedit/pull/378
- Build with Go 1.27.3, which fixes GO-2026-6809 in crypto/x509 by @kfly8 in https://github.com/piconic-ai/pedit/pull/379
- pedit serve: never follow a symlink at the lock path, and check the lock file's owner by @kfly8 in https://github.com/piconic-ai/pedit/pull/385
- pedit serve: JSON events with fixed exit codes, and --root by @kfly8 in https://github.com/piconic-ai/pedit/pull/386
- pedit serve: read-only connections, per-connection caps, and the lock and watch through the directory handle by @kfly8 in https://github.com/piconic-ai/pedit/pull/387
- Add @pedit/serve: run pedit serve for a local app and mount its routes in Hono by @kfly8 in https://github.com/piconic-ai/pedit/pull/388
- Add @pedit/serve/client and rebuild the sample app on the library by @kfly8 in https://github.com/piconic-ai/pedit/pull/389
- pedit serve: keep the document across restarts, with a generation id by @kfly8 in https://github.com/piconic-ai/pedit/pull/391
- @pedit/serve: carry the document generation to the client, and stop on a changed one by @kfly8 in https://github.com/piconic-ai/pedit/pull/392
- Hold a CRLF file as LF in the room and write it back with CRLF by @kfly8 in https://github.com/piconic-ai/pedit/pull/393
- Make @pedit/serve publishable, and shorten the sample app by @kfly8 in https://github.com/piconic-ai/pedit/pull/394
- Publish @pedit/serve with each pedit release, and say what the sample is for by @kfly8 in https://github.com/piconic-ai/pedit/pull/395
- pedit serve: ignore SIGPIPE, so an app that exits first does not cut the shutdown short by @kfly8 in https://github.com/piconic-ai/pedit/pull/398
- Sample: routes before the server, a fixed default port, and a shorter README by @kfly8 in https://github.com/piconic-ai/pedit/pull/397
- Sample: build @pedit/serve before bundling by @kfly8 in https://github.com/piconic-ai/pedit/pull/399
- Sample: install packages/ before building @pedit/serve by @kfly8 in https://github.com/piconic-ai/pedit/pull/400
- Sample: log why pedit could not start by @kfly8 in https://github.com/piconic-ai/pedit/pull/401
- test(web): batch comment limit fixture updates by @kfly8 in https://github.com/piconic-ai/pedit/pull/402
- test(interop): stop dropping the last CLI lines on exit by @kfly8 in https://github.com/piconic-ai/pedit/pull/403

## [v0.3.0](https://github.com/piconic-ai/pedit/compare/v0.2.0...v0.3.0) - 2026-10-31

- Read the ping intervals once, when a connection is dialled by @kfly8 in https://github.com/piconic-ai/pedit/pull/346
- Describe kept rooms in the privacy policy and terms of use by @kfly8 in https://github.com/piconic-ai/pedit/pull/343
- Resume a kept room without pasting its link by @kfly8 in https://github.com/piconic-ai/pedit/pull/345
- Close a kept room from the host with pedit --close by @kfly8 in https://github.com/piconic-ai/pedit/pull/348
- Keep a WebSocket room open while its host is away (relay) by @kfly8 in https://github.com/piconic-ai/pedit/pull/350
- Edit in the browser while the host is away (WebSocket rooms) by @kfly8 in https://github.com/piconic-ai/pedit/pull/351
- Keep a WebSocket room while the CLI host is away by @kfly8 in https://github.com/piconic-ai/pedit/pull/352
- Test the kept room end to end and polish what the host and guest see by @kfly8 in https://github.com/piconic-ai/pedit/pull/353
- Remove the HTTP kept room endpoints and the ?keep=1 page by @kfly8 in https://github.com/piconic-ai/pedit/pull/354
- Keep a room for a day by default and resume it with pedit <file> by @kfly8 in https://github.com/piconic-ai/pedit/pull/355
- Say in the terms, privacy and relay notes that a room is kept for a day by default by @kfly8 in https://github.com/piconic-ai/pedit/pull/356
- Remove --keep-polling and the polling kept room host by @kfly8 in https://github.com/piconic-ai/pedit/pull/357
- Count a room's keep from the moment its host leaves by @kfly8 in https://github.com/piconic-ai/pedit/pull/358
- Bound a room's life from its opening to its end with ROOM_LIFE_SECONDS by @kfly8 in https://github.com/piconic-ai/pedit/pull/359
- Tell a peer that joins a closed room that the host closed it, and offer no Reconnect by @kfly8 in https://github.com/piconic-ai/pedit/pull/361
- Stop the kept-room relay's whole process group when a test ends by @kfly8 in https://github.com/piconic-ai/pedit/pull/363
- Add the kept/ lifecycle backstop to the deploy scripts by @kfly8 in https://github.com/piconic-ai/pedit/pull/364
- Count no zombie as a running process of a kept-relay group by @kfly8 in https://github.com/piconic-ai/pedit/pull/365
- Add pedit close and pedit rooms; print Room: <id> by @kfly8 in https://github.com/piconic-ai/pedit/pull/366

## [v0.2.0](https://github.com/piconic-ai/pedit/compare/v0.1.19...v0.2.0) - 2026-10-30

- chore(deps): bump the actions group with 5 updates by @dependabot[bot] in https://github.com/piconic-ai/pedit/pull/277
- Design encrypted asynchronous rooms and canvas recovery by @kfly8 in https://github.com/piconic-ai/pedit/pull/314
- Add terms of use and privacy policy pages to the public relay by @kfly8 in https://github.com/piconic-ai/pedit/pull/330
- Retain signed text updates for host-away review by @kfly8 in https://github.com/piconic-ai/pedit/pull/326
- Keep text editable while the CLI host is away by @kfly8 in https://github.com/piconic-ai/pedit/pull/327
- Unify room headers and explain connection and save status by @kfly8 in https://github.com/piconic-ai/pedit/pull/331
- Keep multiple text files editable while their host is away by @kfly8 in https://github.com/piconic-ai/pedit/pull/332
- Show host presence with a consistent cloud and brand-green dot by @kfly8 in https://github.com/piconic-ai/pedit/pull/333
- Land the kept-rooms stack for #234 on main by @kfly8 in https://github.com/piconic-ai/pedit/pull/334
- chore(deps): bump github.com/reearth/ygo from 1.51.11 to 1.54.0 in the go-minor-and-patch group by @dependabot[bot] in https://github.com/piconic-ai/pedit/pull/275
- chore(deps): bump the npm-minor-and-patch group in /packages with 9 updates by @dependabot[bot] in https://github.com/piconic-ai/pedit/pull/276
- Fix a race in TestNewcomersDropFramesKeptFromBefore by @kfly8 in https://github.com/piconic-ai/pedit/pull/335
- Refuse comment sidecars as kept text sources by @kfly8 in https://github.com/piconic-ai/pedit/pull/336
- Merge local edits made while away into a resumed kept room by @kfly8 in https://github.com/piconic-ai/pedit/pull/337
- Add an info button with the terms, privacy policy and source by @kfly8 in https://github.com/piconic-ai/pedit/pull/338
- Remove resume records once a kept room is over by @kfly8 in https://github.com/piconic-ai/pedit/pull/339
- Keep comments in kept rooms and write them to .pedit/meta on resume by @kfly8 in https://github.com/piconic-ai/pedit/pull/341
- Keep pasted images in kept rooms and save them on resume by @kfly8 in https://github.com/piconic-ai/pedit/pull/342

## [v0.1.19](https://github.com/piconic-ai/pedit/compare/v0.1.18...v0.1.19) - 2026-10-27

- docs(readme): introduce comments and comment-only and read-only links by @kfly8 in https://github.com/piconic-ai/pedit/pull/231
- fix(presence): keep a guest in a background tab in the room by @kfly8 in https://github.com/piconic-ai/pedit/pull/233

## [v0.1.18](https://github.com/piconic-ai/pedit/compare/v0.1.17...v0.1.18) - 2026-10-26

- fix(session): preserve the latest manifest before mirroring by @kfly8 in https://github.com/piconic-ai/pedit/pull/221
- feat(protocol): key chain for edit, comment-only and read-only links by @kfly8 in https://github.com/piconic-ai/pedit/pull/223
- feat(protocol): sign frames and apply them as far as the signer's link allows (v5) by @kfly8 in https://github.com/piconic-ai/pedit/pull/224
- feat(worker): admit editors and readers with tokens of their own by @kfly8 in https://github.com/piconic-ai/pedit/pull/225
- feat(presence): list everyone with the access of their link by @kfly8 in https://github.com/piconic-ai/pedit/pull/226
- feat(web): open comment-only and read-only links by @kfly8 in https://github.com/piconic-ai/pedit/pull/227
- feat(cli): show comment-only and read-only links with Ctrl+L by @kfly8 in https://github.com/piconic-ai/pedit/pull/228
- feat(protocol): take a signer's frames only once it answers our nonce by @kfly8 in https://github.com/piconic-ai/pedit/pull/229

## [v0.1.17](https://github.com/piconic-ai/pedit/compare/v0.1.16...v0.1.17) - 2026-10-25

- Raise vitest, zod and undici past their open advisories by @kfly8 in https://github.com/piconic-ai/pedit/pull/219
- fix(recovery): preserve room state across host disconnects by @kfly8 in https://github.com/piconic-ai/pedit/pull/218

## [v0.1.16](https://github.com/piconic-ai/pedit/compare/v0.1.15...v0.1.16) - 2026-10-24

- Render canvas text cards as Markdown by @kfly8 in https://github.com/piconic-ai/pedit/pull/211
- docs: migrate project instructions to AGENTS.md by @kfly8 in https://github.com/piconic-ai/pedit/pull/216
- Make canvas cards Markdown as a Markdown file is by @kfly8 in https://github.com/piconic-ai/pedit/pull/217

## [v0.1.15](https://github.com/piconic-ai/pedit/compare/v0.1.14...v0.1.15) - 2026-10-23

- Add the metadata file format for comments, and its pairing in the manifest by @kfly8 in https://github.com/piconic-ai/pedit/pull/194
- Load comments into a shared doc, and read them back to save by @kfly8 in https://github.com/piconic-ai/pedit/pull/195
- Keep the comments of shared files under .pedit/meta (#121) by @kfly8 in https://github.com/piconic-ai/pedit/pull/196
- Check every update to the comments before applying it (#121) by @kfly8 in https://github.com/piconic-ai/pedit/pull/197
- Comment on text in the web editor (#121, part 5) by @kfly8 in https://github.com/piconic-ai/pedit/pull/198
- Comment on the cells of a table (#121, part 6) by @kfly8 in https://github.com/piconic-ai/pedit/pull/199
- Comment on the nodes of a canvas (#121, part 7) by @kfly8 in https://github.com/piconic-ai/pedit/pull/200
- Document comments, and how #121's goals are met (#121, part 8) by @kfly8 in https://github.com/piconic-ai/pedit/pull/204
- Comments panel: cards, resolved list, guarded delete, open counts, show/hide (#121) by @kfly8 in https://github.com/piconic-ai/pedit/pull/205
- Comments: harden after the final security review (#121) by @kfly8 in https://github.com/piconic-ai/pedit/pull/207
- Bump the actions group with 4 updates by @dependabot[bot] in https://github.com/piconic-ai/pedit/pull/203
- Accept 'none' as no caret halo in the themes test by @kfly8 in https://github.com/piconic-ai/pedit/pull/209
- Bump github.com/reearth/ygo from 1.51.8 to 1.51.11 in the go-minor-and-patch group by @dependabot[bot] in https://github.com/piconic-ai/pedit/pull/201
- Bump the npm-minor-and-patch group across 1 directory with 10 updates by @dependabot[bot] in https://github.com/piconic-ai/pedit/pull/210

## [v0.1.14](https://github.com/piconic-ai/pedit/compare/v0.1.13...v0.1.14) - 2026-10-21

- Check cognitive complexity in CI with cccc by @kfly8 in https://github.com/piconic-ai/pedit/pull/185
- Split the heaviest CLI functions into named steps by @kfly8 in https://github.com/piconic-ai/pedit/pull/186
- Split the heaviest TypeScript functions into named steps by @kfly8 in https://github.com/piconic-ai/pedit/pull/188
- Split the heaviest internal Go functions into named steps by @kfly8 in https://github.com/piconic-ai/pedit/pull/189
- Lower the cognitive complexity limit to 20 by @kfly8 in https://github.com/piconic-ai/pedit/pull/190
- Make two tests hold on busy machines and as root by @kfly8 in https://github.com/piconic-ai/pedit/pull/187

## [v0.1.13](https://github.com/piconic-ai/pedit/compare/v0.1.12...v0.1.13) - 2026-10-20

- Log why a room's session ended by @kfly8 in https://github.com/piconic-ai/pedit/pull/180
- Wait for a host that drops instead of closing the room by @kfly8 in https://github.com/piconic-ai/pedit/pull/182
- Check that the room itself still holds the CLI's connection by @kfly8 in https://github.com/piconic-ai/pedit/pull/183

## [v0.1.12](https://github.com/piconic-ai/pedit/compare/v0.1.11...v0.1.12) - 2026-10-20

- Note CodePen's human check in the embeds doc by @kfly8 in https://github.com/piconic-ai/pedit/pull/169
- Check shared paths the same way in Go and TypeScript by @kfly8 in https://github.com/piconic-ai/pedit/pull/171
- Sync several files in one room, each in a doc of its own by @kfly8 in https://github.com/piconic-ai/pedit/pull/172
- Share several files from the host, and add more while sharing by @kfly8 in https://github.com/piconic-ai/pedit/pull/173
- Switch between a room's files in the editor by @kfly8 in https://github.com/piconic-ai/pedit/pull/174
- Mirror a room's other files when joining from the command line by @kfly8 in https://github.com/piconic-ai/pedit/pull/175
- Document sharing several files in one room by @kfly8 in https://github.com/piconic-ai/pedit/pull/176
- Name a command line guest's copies itself, in one temporary directory by @kfly8 in https://github.com/piconic-ai/pedit/pull/178
- Reconnect the CLI when its connection dies without a close by @kfly8 in https://github.com/piconic-ai/pedit/pull/179

## [v0.1.11](https://github.com/piconic-ai/pedit/compare/v0.1.10...v0.1.11) - 2026-10-19

- Make the busy-relay room test robust on slow runners by @kfly8 in https://github.com/piconic-ai/pedit/pull/167
- Embed CodePen team pens by @kfly8 in https://github.com/piconic-ai/pedit/pull/166

## [v0.1.10](https://github.com/piconic-ai/pedit/compare/v0.1.9...v0.1.10) - 2026-10-19

- Embed GitHub source files in the preview by @kfly8 in https://github.com/piconic-ai/pedit/pull/164

## [v0.1.9](https://github.com/piconic-ai/pedit/compare/v0.1.8...v0.1.9) - 2026-10-19

- Define embed providers as files in a build-time registry by @kfly8 in https://github.com/piconic-ai/pedit/pull/157
- Load preview embeds only when someone clicks them by @kfly8 in https://github.com/piconic-ai/pedit/pull/158
- Let people always load the preview players of chosen providers by @kfly8 in https://github.com/piconic-ai/pedit/pull/159
- Embed Loom, Figma, CodePen, StackBlitz, Observable, Spotify, SoundCloud and Miro by @kfly8 in https://github.com/piconic-ai/pedit/pull/161

## [v0.1.8](https://github.com/piconic-ai/pedit/compare/v0.1.7...v0.1.8) - 2026-10-18

- Say that pedit checks the configuration file's owner on Windows too by @kfly8 in https://github.com/piconic-ai/pedit/pull/154
- Build CLI release archives with GoReleaser by @kfly8 in https://github.com/piconic-ai/pedit/pull/156

## [v0.1.7](https://github.com/piconic-ai/pedit/compare/v0.1.6...v0.1.7) - 2026-10-16

- Keep a peer from crashing the host with canvas values JSON cannot hold by @kfly8 in https://github.com/piconic-ai/pedit/pull/146
- Keep the blob route from admitting anyone as the room's host by @kfly8 in https://github.com/piconic-ai/pedit/pull/147
- Check who owns the configuration file on Windows too by @kfly8 in https://github.com/piconic-ai/pedit/pull/149
- Check a canvas node's string fields whatever its type by @kfly8 in https://github.com/piconic-ai/pedit/pull/150
- Keep names and replies from others out of the terminal and the shell by @kfly8 in https://github.com/piconic-ai/pedit/pull/151
- Number frames so the relay cannot replay them by @kfly8 in https://github.com/piconic-ai/pedit/pull/152

## [v0.1.6](https://github.com/piconic-ai/pedit/compare/v0.1.5...v0.1.6) - 2026-10-15

- Note the MEDIA_SOURCES change for self-hosted relays in the v0.1.5 changelog by @kfly8 in https://github.com/piconic-ai/pedit/pull/133
- Redirect plain HTTP to HTTPS and send HSTS by @kfly8 in https://github.com/piconic-ai/pedit/pull/135
- Run OpenSSF Scorecard and add badges to the README by @kfly8 in https://github.com/piconic-ai/pedit/pull/137
- Add Go fuzz tests for what peers can send, and a weekly fuzz job by @kfly8 in https://github.com/piconic-ai/pedit/pull/138
- Harden CI: least-privilege tokens, CodeQL and Dependabot by @kfly8 in https://github.com/piconic-ai/pedit/pull/139
- Attach the build provenance to each Release as files by @kfly8 in https://github.com/piconic-ai/pedit/pull/140
- Raise the sharp override to 0.35.5 for GHSA-wq5f-xc86-pv6w by @kfly8 in https://github.com/piconic-ai/pedit/pull/144
- Bump the go-minor-and-patch group across 1 directory with 3 updates by @dependabot[bot] in https://github.com/piconic-ai/pedit/pull/141
- Bump the actions group across 1 directory with 3 updates by @dependabot[bot] in https://github.com/piconic-ai/pedit/pull/142
- Show the settings popover as open in its tests, for jsdom 30.1.2 by @kfly8 in https://github.com/piconic-ai/pedit/pull/145
- Bump the npm-minor-and-patch group across 1 directory with 15 updates by @dependabot[bot] in https://github.com/piconic-ai/pedit/pull/143

## [v0.1.5](https://github.com/piconic-ai/pedit/compare/v0.1.4...v0.1.5) - 2026-10-15

- Add a Content-Security-Policy to the editor, set by the Worker by @kfly8 in https://github.com/piconic-ai/pedit/pull/131

**Self-hosted relays:** the Markdown preview no longer loads external images and videos by default. To allow them, set `MEDIA_SOURCES` (for example `https:`); see [docs/self-hosting.md](docs/self-hosting.md).

## [v0.1.4](https://github.com/piconic-ai/pedit/compare/v0.1.3...v0.1.4) - 2026-10-15

- Build pedit with a supported Go release by @kfly8 in https://github.com/piconic-ai/pedit/pull/126
- End public-relay rooms after 24 hours, and clean up rooms whose host is gone by @kfly8 in https://github.com/piconic-ai/pedit/pull/128
- Name the public relay's abuse contact by @kfly8 in https://github.com/piconic-ai/pedit/pull/129

## [v0.1.3](https://github.com/piconic-ai/pedit/compare/v0.1.2...v0.1.3) - 2026-10-14

- Refuse files too large to share, and document the security design and the public relay by @kfly8 in https://github.com/piconic-ai/pedit/pull/123
- Build release archives reproducibly in a separate signed workflow by @kfly8 in https://github.com/piconic-ai/pedit/pull/125

## [v0.1.2](https://github.com/piconic-ai/pedit/compare/v0.1.1...v0.1.2) - 2026-10-13

- Fix four local-file issues: config link crash, lost concurrent saves, silent save failures, umask by @kfly8 in https://github.com/piconic-ai/pedit/pull/119

## [v0.1.1](https://github.com/piconic-ai/pedit/compare/v0.1.0...v0.1.1) - 2026-10-12

- Record the zone's minimum TLS version, set to 1.2 on Cloudflare by @kfly8 in https://github.com/piconic-ai/pedit/pull/110
- Document what pedit does on your computer, and keep it in bounds by @kfly8 in https://github.com/piconic-ai/pedit/pull/112

## [v0.1.0](https://github.com/piconic-ai/pedit/compare/v0.0.13...v0.1.0) - 2026-10-07

- Add a security policy by @kfly8 in https://github.com/piconic-ai/pedit/pull/95
- Check the protocol version on connect and ask outdated clients to update by @kfly8 in https://github.com/piconic-ai/pedit/pull/103
- Reject browser WebSockets from other origins by @kfly8 in https://github.com/piconic-ai/pedit/pull/105
- Bound what one room can cost on the public relay by @kfly8 in https://github.com/piconic-ai/pedit/pull/104
- Rate limit new rooms and connections per network by @kfly8 in https://github.com/piconic-ai/pedit/pull/106
- Add a maintenance mode in two levels by @kfly8 in https://github.com/piconic-ai/pedit/pull/107

## [v0.0.13](https://github.com/piconic-ai/pedit/compare/v0.0.12...v0.0.13) - 2026-10-06

- Show install progress with cycling dots by @kfly8 in https://github.com/piconic-ai/pedit/pull/90
- Tell the user when a newer pedit is released by @kfly8 in https://github.com/piconic-ai/pedit/pull/92
- Name the service pedit everywhere it is shown by @kfly8 in https://github.com/piconic-ai/pedit/pull/93
- Move the module and links to piconic-ai/pedit by @kfly8 in https://github.com/piconic-ai/pedit/pull/94

## [v0.0.12](https://github.com/piconic-ai/edit/compare/v0.0.11...v0.0.12) - 2026-10-06

- Show the Come over film at the top of the README by @kfly8 in https://github.com/piconic-ai/edit/pull/85
- Fix image link in README.md by @kfly8 in https://github.com/piconic-ai/edit/pull/87
- Attest build provenance of the release archives by @kfly8 in https://github.com/piconic-ai/edit/pull/88
- Add an install script served from edit.piconic.ai by @kfly8 in https://github.com/piconic-ai/edit/pull/89

## [v0.0.11](https://github.com/piconic-ai/edit/compare/v0.0.10...v0.0.11) - 2026-10-05

- Preserve adjacent image references in authorization baselines by @kfly8 in https://github.com/piconic-ai/edit/pull/83

## [v0.0.10](https://github.com/piconic-ai/edit/compare/v0.0.9...v0.0.10) - 2026-10-05

- Prevent symlink redirection of atomic document saves by @kfly8 in https://github.com/piconic-ai/edit/pull/73
- Require room admission before allocating relay resources by @kfly8 in https://github.com/piconic-ai/edit/pull/74
- Keep new document copies and attachments private by @kfly8 in https://github.com/piconic-ai/edit/pull/75
- Bind shared file I/O to its original directory by @kfly8 in https://github.com/piconic-ai/edit/pull/78
- Restrict attachment resends to host-authorized images by @kfly8 in https://github.com/piconic-ai/edit/pull/79
- Reject room creation redirects carrying Access credentials by @kfly8 in https://github.com/piconic-ai/edit/pull/80
- Update audited dependencies and record remediation by @kfly8 in https://github.com/piconic-ai/edit/pull/81

## [v0.0.9](https://github.com/piconic-ai/edit/compare/v0.0.8...v0.0.9) - 2026-10-04

- Join a room from the command line to edit its copy in any editor by @kfly8 in https://github.com/piconic-ai/edit/pull/71

## [v0.0.8](https://github.com/piconic-ai/edit/compare/v0.0.7...v0.0.8) - 2026-10-03

- Link the editor brand to the landing page as pedit by @kfly8 in https://github.com/piconic-ai/edit/pull/68
- Render Markdown frontmatter as structured metadata by @kfly8 in https://github.com/piconic-ai/edit/pull/70

## [v0.0.7](https://github.com/piconic-ai/edit/compare/v0.0.6...v0.0.7) - 2026-10-02

- Show pair editing on the landing page by @kfly8 in https://github.com/piconic-ai/edit/pull/66

## [v0.0.6](https://github.com/piconic-ai/edit/compare/v0.0.5...v0.0.6) - 2026-10-02

- Add project configuration and reusable file templates by @kfly8 in https://github.com/piconic-ai/edit/pull/63
- Simplify configuration and template documentation by @kfly8 in https://github.com/piconic-ai/edit/pull/65

## [v0.0.5](https://github.com/piconic-ai/edit/compare/v0.0.4...v0.0.5) - 2026-10-01

- Refresh README and add one-click self-host deployment by @kfly8 in https://github.com/piconic-ai/edit/pull/57
- fix: select the maintainer Wrangler config explicitly by @kfly8 in https://github.com/piconic-ai/edit/pull/59
- Isolate the Cloudflare deploy button server workspace by @kfly8 in https://github.com/piconic-ai/edit/pull/60
- Make shared-link recovery guidance gentler by @kfly8 in https://github.com/piconic-ai/edit/pull/61
- Automate Homebrew formula updates after pedit releases by @kfly8 in https://github.com/piconic-ai/edit/pull/62

## [v0.0.4](https://github.com/piconic-ai/edit/compare/v0.0.3...v0.0.4) - 2026-10-01

- feat: include pedit binaries in GitHub releases by @kfly8 in https://github.com/piconic-ai/edit/pull/56

## [v0.0.3](https://github.com/piconic-ai/edit/compare/v0.0.2...v0.0.3) - 2026-09-30

- Try ima behind Cloudflare Access on an ima-lab Worker by @kfly8 in https://github.com/piconic-ai/edit/pull/9
- Sign in to Cloudflare Access with cloudflared, and speak plainly by @kfly8 in https://github.com/piconic-ai/edit/pull/19
- Pick the editor language from the file extension by @kfly8 in https://github.com/piconic-ai/edit/pull/18
- Add Vim keybindings to the browser editor by @kfly8 in https://github.com/piconic-ai/edit/pull/21
- Add a Markdown preview pane with images and videos by @kfly8 in https://github.com/piconic-ai/edit/pull/22
- Start a room on a scratch file when ima runs without a file by @kfly8 in https://github.com/piconic-ai/edit/pull/25
- Explain why a file cannot be shared, suggesting close names by @kfly8 in https://github.com/piconic-ai/edit/pull/26
- Let readers pick the editor theme, page scheme and text settings by @kfly8 in https://github.com/piconic-ai/edit/pull/27
- Fix Tab and last-line dd/p in Vim mode by @kfly8 in https://github.com/piconic-ai/edit/pull/28
- Make the editor usable on phones by @kfly8 in https://github.com/piconic-ai/edit/pull/29
- Colour the whole page in one theme, picked from a gallery by @kfly8 in https://github.com/piconic-ai/edit/pull/30
- Edit CSV and TSV files as a table by @kfly8 in https://github.com/piconic-ai/edit/pull/31
- Build the web UI with BarefootJS, starting with the ended banner by @kfly8 in https://github.com/piconic-ai/edit/pull/33
- Move the header to a BarefootJS component by @kfly8 in https://github.com/piconic-ai/edit/pull/34
- Finish moving the web UI to BarefootJS (settings, table, menu, layout), with #32 by @kfly8 in https://github.com/piconic-ai/edit/pull/35
- Make the table look and work more like a spreadsheet by @kfly8 in https://github.com/piconic-ai/edit/pull/32
- Read stores as signals in components, and stop republishing unchanged peers by @kfly8 in https://github.com/piconic-ai/edit/pull/36
- Reconfigure the reader theme so line height changes remeasure the gutter by @kfly8 in https://github.com/piconic-ai/edit/pull/37
- Remove the Font (Monospace/Proportional) setting by @kfly8 in https://github.com/piconic-ai/edit/pull/38
- Add attachment messages and blob encryption to the protocol by @kfly8 in https://github.com/piconic-ai/edit/pull/39
- Store encrypted attachments in R2 while the host is connected by @kfly8 in https://github.com/piconic-ai/edit/pull/40
- Save pasted images beside the file on the host by @kfly8 in https://github.com/piconic-ai/edit/pull/41
- Paste and drop images into the editor by @kfly8 in https://github.com/piconic-ai/edit/pull/42
- Show images added during the session in the preview by @kfly8 in https://github.com/piconic-ai/edit/pull/43
- Move to BarefootJS 0.39.1 and drop the workarounds it made unnecessary by @kfly8 in https://github.com/piconic-ai/edit/pull/49
- Read and write JSON Canvas files as shared structure by @kfly8 in https://github.com/piconic-ai/edit/pull/45
- Share a .canvas as nodes and edges by @kfly8 in https://github.com/piconic-ai/edit/pull/46
- Show a canvas room as a board to edit together by @kfly8 in https://github.com/piconic-ai/edit/pull/48
- Edit a canvas as JSON beside the board by @kfly8 in https://github.com/piconic-ai/edit/pull/50
- Show others on a canvas: what they select, type in and drag by @kfly8 in https://github.com/piconic-ai/edit/pull/51
- Canvas: edges with square bends, and a visible caret on dark themes by @kfly8 in https://github.com/piconic-ai/edit/pull/52
- ci: use Codex Terra for Pullfrog by @kfly8 in https://github.com/piconic-ai/edit/pull/53
- chore: rename ima to piconic edit by @kfly8 in https://github.com/piconic-ai/edit/pull/54

## [v0.0.2](https://github.com/piconic-ai/edit/compare/v0.0.1...v0.0.2) - 2026-09-25

- Close a room as soon as its host leaves by @kfly8 in https://github.com/piconic-ai/edit/pull/4
- chore: add Pullfrog workflow file by @pullfrog[bot] in https://github.com/piconic-ai/edit/pull/6
- Rewrite the CLI in Go by @kfly8 in https://github.com/piconic-ai/edit/pull/7
- Explain why a room could not be created by @kfly8 in https://github.com/piconic-ai/edit/pull/8

## [v0.0.1](https://github.com/piconic-ai/edit/commits/v0.0.1) - 2026-09-24

- Build the minimal version of pedit by @kfly8 in https://github.com/piconic-ai/edit/pull/1
- License under MIT and ship third-party licenses by @kfly8 in https://github.com/piconic-ai/edit/pull/3
