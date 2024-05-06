The transport setup-node is the primary instrument by which the skywire network architecture may be adjusted.

In order to do this, every visor must have configured the same primary set of transport setup-nodes - these are defined in the conf service at https://conf.skywire.skycoin.com

The transport setup-node (public key) is whitelisted by the visor to be able to request that a visor establish a transport to another visor.

The transport setup-node is run with `skywire svc tps` and a cli is provided to interact with the running transport setup-node over http.

![image](https://github.com/skycoin/skywire/assets/36607567/a6560737-1e58-4937-8aaa-eab2cab23fee)

The available commands are provided to `add`, `list`, and `rm` or remove transports from remote visors.
Transports established by the transport setup-node have the label `skycoin` when viewing the transports for a local visor with `skywire cli tp`. However, these transports have the label `user` in transport discovery, which is not accurate. Only transports which have been established by request of the transport setup-node may be removed by the transport setup-node. Only transports which have been established by request of the transport setup-node are listed with `skywire svc tps list`. Adding a transport which already exists does not change the label, but the visor should respond with that transport if asked to establish a transport.

in order to connect clusters of visors which have transports between each other to other clusters of visors with transports, the following command is employed

```
skywire cli tp tree -g | grep -E "└.*┬" | grep -Ev "sudph|dmsg|stcp|stcpr" | cut -c 60- | awk '{getline key2; print "timeout 10s skywire svc tps add -z http://127.0.0.1:8084 -t dmsg -1", $0, "-2", key2}'
```

The above command parses the output of `skywire cli tp tree` and returns a list of visors which have the most transports, and parses them into the commands which may be run to establish transports between those visors.

```
$ skywire cli tp tree -g | grep -E "└.*┬" | grep -Ev "sudph|dmsg|stcp|stcpr" | cut -c 60- | awk '{getline key2; print "timeout 10s skywire svc tps add -z http://127.0.0.1:8084 -t dmsg -1", $0, "-2", key2}' 
timeout 10s skywire svc tps add -z http://127.0.0.1:8084 -t dmsg -1 02995386b01a1fcafee02c907b1bd6a7d8900977bbe2c45d31ad60d3c2db456f67 -2 0203018623fd74857266f7fc288caa14dec70c7b46d2c611c8caf301610f6aba3e
timeout 10s skywire svc tps add -z http://127.0.0.1:8084 -t dmsg -1 0225d6f0030f9a103d06eb8132c73d531e8d7af00595692eebab3af47ed8ff49b8 -2 0289342f296294b61528593738f412e84166e221524a0a3496b92d31c4c758e897
timeout 10s skywire svc tps add -z http://127.0.0.1:8084 -t dmsg -1 029e724c1f40cb3820b13b5de7a5949fa8ea439a1757f964895b8940db406ab374 -2 029f53eb858ccd35b2c0c9a962e840eccca69fce1f9ab3494f2b5aa56175209555
```

The output may simply be copied back to the shell in order to make the transport setup-requests

```
$ timeout 10s skywire svc tps add -z http://127.0.0.1:8084 -t dmsg -1 02995386b01a1fcafee02c907b1bd6a7d8900977bbe2c45d31ad60d3c2db456f67 -2 0203018623fd74857266f7fc288caa14dec70c7b46d2c611c8caf301610f6aba3e
timeout 10s skywire svc tps add -z http://127.0.0.1:8084 -t dmsg -1 0225d6f0030f9a103d06eb8132c73d531e8d7af00595692eebab3af47ed8ff49b8 -2 0289342f296294b61528593738f412e84166e221524a0a3496b92d31c4c758e897
timeout 10s skywire svc tps add -z http://127.0.0.1:8084 -t dmsg -1 029e724c1f40cb3820b13b5de7a5949fa8ea439a1757f964895b8940db406ab374 -2 029f53eb858ccd35b2c0c9a962e840eccca69fce1f9ab3494f2b5aa56175209555
{"ID":"2084a953-9279-06f0-bb26-098fb913c74d","Local":"02995386b01a1fcafee02c907b1bd6a7d8900977bbe2c45d31ad60d3c2db456f67","Remote":"0203018623fd74857266f7fc288caa14dec70c7b46d2c611c8caf301610f6aba3e","Type":"dmsg"}
2024/05/06 11:01:08 Error occurred: unexpected HTTP response status: 500 Internal Server Error
2024/05/06 11:01:29 Error occurred: unexpected HTTP response status: 500 Internal Server Error

```

Note: it may be necessary to repeat the above outlined process multiple times in order to establish all the desired transports.

The change in the map of transports may then be viewed with `skywire cli tp tree -g`

![image](https://github.com/skycoin/skywire/assets/36607567/a9ff6378-e035-4a6e-be3f-cffbea1986b5)

```
Tree        *Online        *Offline        *Not in UT      *source      *dest    TPID                                 Type
└─┬02995386b01a1fcafee02c907b1bd6a7d8900977bbe2c45d31ad60d3c2db456f67
  ├─┬02c2ac178046c6e7cbc0bb2736ac7039d12da4b07cfda4c5448afbfe633c7fff4d          e41fc692-4a0e-0696-b662-ba4317196785 dmsg
  │ ├──03f61e0450775174f81e520ad266357ec81057671a5b1259e56941e136e93dc99a        fe05bf63-acd9-0809-8b37-42a4b6dd58a1 dmsg
  │ ├──031a9965e76698797db16d7e98d509eb6048687ebce31b4f689532e0aff89a5283        0d2d4be6-5239-0703-bce4-4206b5dc54c3 dmsg
  │ ├──0393c1e1604f9ff4c96bdb2efee9bd0b20c3a01d55c8cbf8935bdbc7ef55ed0efb        01f5ffbf-af73-04d1-8a43-a0bccfd257d9 dmsg
  │ ├──02b6a178ef8ea639eb395fa0ea90b1a0adb6d5ccdb4e9b9725e6cab38eae6e76fc        a41a5910-ff14-037f-a250-bf54cd592518 dmsg
  │ ├──03a62aeb98b39e0fef4db87c8a0ad096bd69affe83b371af0f8d6b381e41ca7a64        1b66e579-7cf8-042c-bdd3-070b31945e8f dmsg
  │ ├──02d050197deb1a691bc76dbf6bd9b129131b560d93d4b3c07be6c0eaadabcee1e2        5978d1e1-d3f1-0486-804c-2e74f825ebdb dmsg
  │ └──02aa8d40b27fbace839ae57b291edbe91bab1c66da7958234d866b4453ca385fee        e85c1f88-9a81-03e2-a6c6-3c94656f012f dmsg
  ├─┬02aaa20a2e5d41203c2a3a7bc251353a0b5cc67840eeefe9e7277a5908df0a54b7          665bd441-7284-0111-86e0-f8a03251027f dmsg
  │ ├─┬03882de9d2047f81514f6b8436663c007d696daae2f7b4aa086a787b8505cbf98f        2be6bb28-1cf2-088f-aa1a-fe9b1b8e87b2 dmsg
  │ │ ├─┬03c641693840c6c53247271d2124b8ec22ac7c8f1f4c5feaa09b22e4c28046a50b      fa9cec86-0abc-085e-a920-f70ace9c32ce dmsg
  │ │ │ ├──0224561951a382a708aeb78127159d96f4e5e47a402828abe43a94a1a27b8bc304    f9ea2ca8-b515-04d4-a9ea-d67e377cf609 sudph
  │ │ │ └──03fe986e5de92cb60f2921a93253e2fca084c297d7cfee4285e13a5d73832c8cf8    3696ddcb-c965-0cf5-a417-dad18b48d9e2 sudph
  │ │ ├─┬03f3d7e5153914e9909fc7319047b5ecd2d0ba4c4b8d90ed205f0d69534eec9b84      b47761c6-7496-03e0-8a23-8edd063b858a sudph
  │ │ │ └─┬026a2cc322d98e134a74bd6884dfd9771947c467febcc15762e60d96a6b5b06dc4    ad4f0288-2644-0d68-93f7-9d9f67cfeda7 sudph
  │ │ │   └──0261f6274905aba86adc12982c0769639e6e51462630fe5ef5ac4fa3902fef9472  3790fcff-8373-0b13-8a91-8d666c14e389 sudph
  │ │ └──0289d42519edb96dc30e14f695d30442e00a8dd89c54c78fdb7d040a47430ab55e      ed3089fc-a82f-0994-aab6-bed03632de5e sudph
  │ ├─┬02ce5f810215d328a403e21ad479662956298d2c13b1ede5860dda517e698e6718        07ac64b6-822f-0384-b7a2-1af60a2931ab dmsg
  │ │ └──0258eff337d3c5c98aa6617a2c50df4421e236678421cb28ff761b1fd1d85c2685      daba06eb-1540-0c34-ba05-558c501a3a4b sudph
  │ ├─┬02185dd628518233f341d05fade69f711d402f160ee6e7ade600300a058fba232d        06dc6e6e-4ea2-005d-8289-0e7b40cc3db3 dmsg
  │ │ ├─┬024780d6016cd45bf3b73738a188db93c13df72184300a519353b96cedbedf75b0      bb409c8e-83db-0024-9821-771faef9db9e dmsg
  │ │ │ ├─┬02481dc2e809fd4b1493696a8b53e5dcb423391cc266f65f0ea241ea76441bbdb6    f52a41dc-2ced-0611-ab83-6fc944e6704c dmsg
  │ │ │ │ ├──030d83ffe11caeb99c12a64796ecee20ae9dcadc7c9b8ec7551a73545a37b3d851  4efec538-6aa6-051b-be8c-4539cc4eb11d sudph
  │ │ │ │ └──029fffe4ffc40d15d2d739b21c8d69c1a7b63e72ad9a6827c6c370cea01dc8e5d4  e29251f4-d9d6-08a6-8193-b19f35c325e7 sudph
  │ │ │ └──02c87b9395fc04af5dbb72aaffac0dbbfbe6a8bfa362123edd0fe8b64512929848    eda6a46c-fecc-0207-bb52-d4aa4712cafb sudph
  │ │ ├─┬02385cf15b4acb1e8b4fe248c5d07a228b3485f53a66939cb149cbf74dc3b433a3      7fa67ba3-9c75-0f4b-a54d-5c21f057ce08 dmsg
  │ │ │ ├──02fba6f2c8bf0ce95aaf97fe301e28f49a845d94aad1780c1f3c55c88a66bd180e    3076423b-e07a-069e-938d-02752b44c689 sudph
  │ │ │ └──03663a71fae64a169546c79d74f6770f5de4133ffd2e4b0c89fba2e435da04a396    e8f99ab3-0721-069b-9a8a-39ac3bafdf16 sudph
  │ │ └──032d04000b5b151a54bdf852303fbfda1dadadb6642cc64e30820a9fa816dada8d      0dee22d7-b0d3-0321-b569-ddcf034107cf sudph
  │ └──0365d30417afb5702a1d7901917d2c2d3c45d5b57ad27dbbac8007fd1a373da798        7ce4e7c7-643b-0a8b-adc2-af9f435282c0 sudph
  ├─┬0242839a891029bf9436a21b73c9361d4dd185c4b6d415f643ad0f4c7dffbb0fed          3f68045e-2961-0a83-b077-c2ff7dd797a3 dmsg
  │ ├─┬022740f4ac8837e2847c5c61a61f2ee80bdbc6454c31e5b0f9616ff5a96173fe46        a38a20e0-1582-02ea-8b90-c9f8a1bb226f dmsg
  │ │ ├─┬0260d9bb4e6f2121509cfcd2c36e18868488356f0d909ceaca067cde393c8f1f45      29302a22-302a-0b8b-b713-a4753f5f1ed1 dmsg
  │ │ │ ├──0220864bcc43a50293dee0b905579de167189f56d7b9fae3c69e18ed2d5e6a5f90    cf71f4eb-8362-0b09-a296-468abc01d1e5 sudph
  │ │ │ └──03b537b7406fdc3b39502ce6750d349f406f13715ed47991caf25d865ab7acce31    f496b463-1cb3-040e-b101-85c6d7f65e17 sudph
  │ │ └──03c1368419b656e8adeb4ec742c8eab06da8bfc3f05253dea6056f798f79874085      66991ab6-351a-0edd-be98-af8477d6d3b4 sudph
  │ ├─┬024925add275c555f4efb5ef519b75cdaeb6368afb3188762253ab42fe668827a6        ec53887f-9b95-0b43-ae42-42f87c01cfbc dmsg
  │ │ └──0221b122b52e48eb590d2c87a71b7e9ce47fad03860591bdd1858dd322df2eca4b      70cc6493-5fc0-017d-b9fe-ee738dc8c541 sudph
  │ ├─┬02e09ce94d844bd004ca7427177a244093461e8be301d648fffe67cc680eba7e73        8029bebf-38fd-0233-930d-04de410daed5 dmsg
  │ │ ├─┬03773464102a7fcb9021962a4a6cf3c6a23739a8720e8b43280b1fd078cfbd6bfb      b21dad39-a0b0-0a21-b762-a199b187d34d dmsg
  │ │ │ ├──02ea17cb233c0991a7719cd721a287e6cb1866d9f730a2aa3328ddcffbbdc31533    f4e9afd2-5ee8-0951-aa85-17e0ffc8a289 stcpr
  │ │ │ ├──039398d8351606b495c79b7109af22954e0069c16f420539af6c70a5d28cca67b7    73520be7-c309-0f49-b594-6bc8fd100cbb stcpr
  │ │ │ └──03fabaf862fc1edef98ed9c7975016eee0bede3becd08f655bf019a078f9fdae67    0e8e3c23-c0b8-0171-b11d-4c537321dfe7 stcpr
  │ │ ├─┬0352824674488e31fbdb31e83350d3cacef6ec981c4fbe56d1a680ffc0f2b612f0      ecd56a98-e3b0-0ec5-a667-b4cd2199ba87 dmsg
  │ │ │ └──03163e8a111ee9cb025fbb0ba1811f562d9870ad3ad37e868570acf49394726dbf    9c64d48f-1168-0a75-90af-5e15a428cfe2 dmsg
  │ │ ├─┬02b5c872a14c026ee20b5f2fee43014e6a5e5fca53d5b2166e82b51d9bc387a827      bdc27a75-03da-0cda-9a7c-c181a36f0016 dmsg
  │ │ │ └──02c42b9233fb4d71067ddeda4ac82fcbc3a8d6b4bb104a7be36d454bac2351d89c    db541370-cbfb-0f1b-af37-d2b060f126e6 dmsg
  │ │ └──02b2c1b3ee9e40ec27c1c59b7578a1d5081a82d0958dd6f0d5dde4783975e6e96e      f1c8a5ab-85d9-0213-9b72-e86a8c775d01 dmsg
  │ ├─┬0210b9bfa3e5731dc5bd42654e6166523ff4135dcafdd2bf9d2a5bfa6c200cb77b        7c762d83-0064-0596-a538-10956d899b7a sudph
  │ │ └─┬0397c1a1f586ecafb92fd202d9f24f4df89763c391ba288fd01edc92af5f8095b5      d0444cf6-73ba-0a40-914a-768a0968797a sudph
  │ │   └──0320fac79380a0c1eb490b0a8b9c127f38d19775773abfe451bf90c1cc3958dda9    3560265e-9f45-0ba3-a24f-6abec12f4426 sudph
  │ └──03dd0bd11dd63d3ff8b2cb43dea302828d593347ef70e7ff5ad883cf69b6da51fc        ad9273b0-8a3c-055f-b6e4-5535f9c8ddf7 sudph
  ├─┬0203018623fd74857266f7fc288caa14dec70c7b46d2c611c8caf301610f6aba3e          2084a953-9279-06f0-bb26-098fb913c74d dmsg
  │ ├─┬02b451e37eaecc8cdb881bbe1bed67f2b0efbdcb29e5b19e6be9eb857681dd6bae        42c78425-618b-011a-b33e-a0c8963a0821 dmsg
  │ │ ├─┬02c21ada85906e8f88f7bba61020b178ffc4de304c0a7c705a9e43b7510f959ec2      ea49f444-86e0-03ff-817f-6e42a5221179 dmsg
  │ │ │ └──03aea2c25fc4e778286d95deef4062c058f4959d6f225afa58bd1c4f1e1aa25ba0    04093afa-5f17-095a-a0d3-50a0a52e4463 dmsg
  │ │ └──0323272a60895f56aad82cb767fb5c413807adcf7c9fb0578b1b1c5807c7f29d4c      a6ada4cd-e0fd-0c4e-b042-6331dcac569c dmsg
  │ ├─┬0220001171c8eb69bbd0c858ed10d1c2641a7b0e6dbdffe82d61ee86891e5afcd1        013d7035-2aca-0e8c-925d-6c1406bab331 dmsg
  │ │ └──02ff58eee0296feac3a7ba261b55906e0af9fe42974879130956f63b986af6b141      fda77000-a27a-0e5f-b9d6-74d79f8ad69e dmsg
  │ └──03c562bb5f91b76c4039b4400b595a733972f5bcd6055797b66b168dfaee5cf2ec        4961f73b-3dc9-0b0f-9c53-690cfb0cf8ac sudph
  ├─┬024f2ce77eea6209ad9c2fb70fa5c3d228d6643693fbe4e3158ce613cc14be4c46          3ab9328c-e933-0017-8a9c-227aed479cda dmsg
  │ ├─┬029c2422ff581e278a6558ec39538869836efaf8f82239f4a35d4a2600ff4450c8        fb90a800-eb5f-0396-acd8-eab5ee8e460d dmsg
  │ │ ├─┬02c88835fe3b7424b8a867430cebc8f2e105b18eaab6628ea4b280c94893b041a2      8abb27d3-de6d-0a13-a464-bc44838cb112 dmsg
  │ │ │ ├─┬022800ef51f165ca4a1e5c4ca0dbdfbc3c1888cbf58bf29fc788e341f2c554475e    1239e0b0-6e95-04ab-b9b9-e06939dc2fff sudph
  │ │ │ │ └─┬02d7aaeaf1d68c37261f50ab28c81f058cb048c810b0ccea6cf12d8ea1ea370fcb  69d5b0c2-81a6-0dfd-bfd6-4ba4b589f405 sudph
  │ │ │ │   ├─┬0330312544ab5bb852abd70f614c869e9c6d7f5dc31fdbab8fa8973d0dc83a8ce9 aaff2245-08b1-0bc1-8a2e-6e434ef4ecb9 sudph
  │ │ │ │   │ └──026cac23167197d2ab5b65b24ce4afcb5998f1d6cf58f99eb575e6beded08cc7f8 51a73ff9-3108-09a8-9cd3-1c61e72a7214 sudph
  │ │ │ │   └──02031232e0ee7a223dbd971c6c47d99bc8867d833af9ef5a5093eeb1b06a09721d 5638a382-89fe-0360-ad85-9f636c994b95 sudph
  │ │ │ ├──02e0362fd8a61a5bc82e7358e461cbd3447e086b67891c277d486676eb4e10677a    840cfb2c-3eb1-0738-b0d8-18cabc22317c sudph
  │ │ │ ├──02bddb655b64a5cf1a8e2ddc7bbcdfad2703da5b3799f0b064ebdbacf7594d3c17    c3c9a067-f7b3-0578-9bb2-6f7a501c1c3a sudph
  │ │ │ └─┬031b7f440f0f6388b1a55bc1a0746b197c82b6f28e3db22db6d9a67f05c1481604    398ad90c-ba9f-0512-830a-f80246a942d7 sudph
  │ │ │   └──026326699b5928cf258ad24df2426d355784884818be01e46651db0481da37ad99  7667ac5f-b721-0b72-8a1d-a458338a8870 sudph
  │ │ ├─┬03382d842a768876b127777caa4d4a6b51a8645271df6ae001767301fbd952f763      15e95e65-5df0-0ab1-aca7-4f92fd2b2f8e dmsg
  │ │ │ ├──0236071a9c6edbe68e3c9ed737822eb7941b675fae373188753c9e2177a5540276    d541077f-5dbc-06de-81f1-6067eafcd2e8 dmsg
  │ │ │ ├──03e0b265fd3d7e8904681705e803759aca55f81b4e3969cb93cb3fc6ca9a814682    9c4c8106-ecf2-0b1c-86fd-b5e3d6e246e6 dmsg
  │ │ │ ├──024fdeb1fc60942004c46902790428fea8275a8f18acbe0991f748e42bc4da2c35    310e67f3-7e7a-0011-a57e-cadfbd3f212d dmsg
  │ │ │ └──02001319d25a66609b64cc389bd0dcee6d5b4ab93bd139186c47d1d6cbe955e7e1    2baf1dec-3ea9-0e16-bdb6-354fd425bd9a dmsg
  │ │ ├─┬02bae322a06e0f9e76fd1c1e6e2a61c60824c42cb343f3b206a85b6a2fc8311123      456f4855-aec4-0526-8b09-7ee93de7e03d sudph
  │ │ │ └─┬0223333c82bddba63598e6d5984294067b64e121e2aecf4579b43c49c7a5a63a97    99b82a4a-4503-0243-8788-f5daf251570a sudph
  │ │ │   └─┬02d1caa2f585317f7a988a9df88fc006273418c5b61a826b2cfac39978a5f628e0  9af618df-7445-015f-b458-4bd1cee4b89d sudph
  │ │ │     └──03221e5ddbc348d995edd3efc6b32e7593fa057cc1cc17d220f044e01a1ae96806 49fa4e8d-9c91-0299-af1d-928e6ff2d45b sudph
  │ │ └─┬02a3cc63b7682145b6152f7097ceab5f32683ee0d546c55739d5279cbcc16504fc      957338d0-bf28-0e3b-89f0-6f350aba8554 sudph
  │ │   └─┬027a384607a53581845f0629153069d1d2dd8dbea9566eb07286dd971dfd6534c7    f8e25b65-1167-0387-ba6d-708a06ce0fdd sudph
  │ │     └──037019ab3ecd28f22d3558bdf358a7c8512e9b5c70d2b64cdb4b2d6c3b36ee9ff5  eee75e1e-d91d-00c2-a3a3-ddf2424d8d49 sudph
  │ ├──02169d65f3b74dd4206c56bec1f934df5e32b06fdc56517e648fdae44c7ffccbd7        e85e79ad-d1c8-09a8-8d83-08dd2ce2510a dmsg
  │ ├──02da24176ade6b375f0ef11f03fbac6c84d09d0b8430165b179462ede297c0b72c        ef460216-9d05-032e-8cb3-7c98787e2d43 dmsg
  │ ├──0366f02f5dcbd2e71667d91b1acdc24178f2896a2710f4714fe0e661aae49d0aea        9356c0cd-bd44-06bc-a371-212a3eb9eb5b dmsg
  │ ├──03fb46bc8a371785bb7230ece4078ca95ce3cc18805eeb3fa23ac00f8ce5a8cec9        c317f508-2ec8-0b37-a09d-1a18f9ede138 dmsg
  │ ├──02564875ee3f110c4781ddf335fe2c7cbacf873fc8b09fb7b70ada774a85752c2b        248d2329-2f90-00b1-9e73-d32683ea688e dmsg
  │ └──036955f7eb7ce35dff331838140849d4c399ffc37ae477710b462a6bfef2e86a67        a88ce550-2793-0b7a-b302-ff2fe9ed557f dmsg
  ├──032ede76d21381af3a1d98eb362f31efd0d460a3e36cabf0e5ca4352d4f644eccc          a949e95b-b09d-013e-af27-9fd9328a2c5a dmsg
  ├──03a764b50f98ffd03a2e05bb91a575e903d76d83fb50f423bc2b22fbe989bc648b          4a6d0b0a-2d15-0f0d-b2b7-5a8de704342b dmsg
  ├─┬029e757174e1d804bfe703f0fb17b37694f287b06b271a53df7808e8d7295c63a7          2b917d3f-8a96-0839-9360-29629b8e6a0e dmsg
  │ ├─┬02d6393cd4d973083ac7130dbf35947a0ce296210dea5ce91f64029649cfbc4169        d417e5f1-2841-0d90-afc2-22208b9f8cc8 dmsg
  │ │ ├─┬039eb2deadce06b3a029323a70d4e69918ef13d0e255ae0705717cdd19c1edc8b8      c9d64928-7caf-0bf2-8040-a4b5d5906b29 dmsg
  │ │ │ ├─┬03c469eaab01bb70579c77c8e38983e50db2c46210ba2af511d915f74b2db2ce2a    5b3431e6-e2ae-03d3-8a8b-29fbbb080725 dmsg
  │ │ │ │ ├──02f6eda1744fea9c0e16108ded5ff4849cb195d73038099190419c8e68de985711  033a4865-a913-0417-9dca-186178150584 sudph
  │ │ │ │ └──03e540ddb3ac61385d6be64b38eeef806d8de9273d29d7eabb8daccaf4cee945ab  26b5bfa4-c7f8-09bf-91f5-d560bfd4dc76 sudph
  │ │ │ └──02cc6930c3d476123eb9a53f2adbbb06efb4617db2c69d7f161b5c2b7812de4571    30592868-b116-0ce7-b5ff-d5a10f7f3465 sudph
  │ │ ├─┬02f9431be4d53433a31de5118b50f2f87a23691a53f486d5996cb00b19bff765f1      9fc80e4e-8d31-0ac6-90d7-1d022819653e dmsg
  │ │ │ ├─┬02fca13de530dfaa41fdd3c8e58d674a5c85348c4fd5bd839740dbdb9014397243    6715b782-a413-0138-a72c-0814ecc0324c dmsg
  │ │ │ │ └──03a259da09fd388b5bfd305a6e6f4ee86995803bb12216c54753d857936bc99960  a4b7c9c9-8516-099b-9a92-6d5e688c2e4a sudph
  │ │ │ └──03b98c73242cbd73fded3c06f48e71237557465419b218c4c22ef46b14447fbb69    7d3a785a-8395-0206-8f81-d6a064527c2e sudph
  │ │ └──024a7c094c06cfa803b26e348697b2dba850f922456f9a2cc39d248ed14da1a874      a61743f1-9096-02d0-92d2-e99db6e208ce sudph
  │ ├─┬02a8bcc5325698f73c9f7f1595c0c7feaca17760781a200d342fd1fc0d0e846d59        e6d1885a-c41f-0d30-8587-fc4181fd685c dmsg
  │ │ ├──033b4513a5c7a62f1c1edcdc41fd8da7306279c9dc569f0823e6a971458ebfc8a9      9ae8356d-051d-01a8-a0d7-424dcf5e56b5 sudph
  │ │ └─┬039b61cb88caf9d18104cd661a242607ba174f33fa5df548e6eb5308414002f570      eeca93c5-bf9e-0f8a-a6b9-3c6688c5f97b sudph
  │ │   └──0395242ebddf10838444da0e77e775aa791c1a3855d6625fae68b649a44c560c02    d343f030-2760-0940-a171-06f7e2be7f75 sudph
  │ ├─┬03ca6167633351a7931474d6fd3447709bea21787fe93b2eb675cff830d15bd7bc        0055e456-e8fe-0cde-be43-e9cd489f9d59 dmsg
  │ │ ├─┬03d20fa0938f44f59f2590f5d28a9209a191b03bdd454f9f6b1c3b2331e682b7ae      c524b0aa-b4c6-0e1c-a0ec-3bb6f18031bd dmsg
  │ │ │ └──02b845e3903752f1ecf730269fd5866adedf16008039ef4e6703b2a154b90029ac    56bc8b59-41bf-0a5c-b14c-931264005bc4 sudph
  │ │ ├─┬02391292b6e143e00c482a4acd6951300562fca0b726a73b517f0ef9ec7fb822b1      6b11cad7-708e-0aeb-858a-fbcfc0a25612 dmsg
  │ │ │ ├─┬025393e71e6881b7938fd73cba611f2f78d33e26ccb03abb9f6b59eae6a6d45708    d7f2ab1f-325b-0f3b-b712-cf6febf9b4dd dmsg
  │ │ │ │ └──03185413db8e87b9800281ef9819a55d80464d8777eff44ff0d55f8bc2cdec4b42  a4d32179-e352-0034-9c88-1c2365fad794 sudph
  │ │ │ ├─┬03d2acca39bea1a314db2f582a2a02f564af482b93dfca1c956fcf8e0842dbbe12    c6fbbbc1-8b5c-08bf-95fc-34d31119e209 dmsg
  │ │ │ │ └──03414417829b7132f4e4a30bd1a2960ac9bc97ce1b2c9e611723f1c81519d853aa  38c465c6-316d-06d6-ba76-26e2162106c7 sudph
  │ │ │ └──02829ffe43368ff08784d35f64774ad74ac182e0d8d7a95aa0bc5af025089a5b0a    0dfaac4a-da64-069f-b28d-62dc44f7a172 dmsg
  │ │ ├─┬0214e8296f75aea036535a2e87cf25e6f32d6a2ee5a30abd66a0bc5ad27ea3c407      b820c078-3344-0a6e-beea-ecee64bdca6a dmsg
  │ │ │ ├─┬021e7d4eac58166185dd254d849c54b922cb382fab73bcdcacc342ea7e460c2f3c    62d987ae-4f2c-0bfe-a82e-d6d168cae7a1 dmsg
  │ │ │ │ └──032d0b64edb33002783d9b304733f5cc82c37efa7ba4a2f105a409e55a78b6a2a4  3bc8c3f9-ad3c-0b28-ba8c-64f2b5cb3fae sudph
  │ │ │ └──0354f073c33c10ff0fae1b7728ea50b49c90c5cae5a0047cfc60f0964285488b52    7d7ebd45-c07b-01d4-a2aa-13cd319a7dc6 sudph
  │ │ └──03a623c1055bb1293b0795e5f0da75e47c39870a0a3d21f447d3b6a425a193579a      3cacca36-ad60-06e0-be0a-0cfa721d28ef sudph
  │ └──035677d6627551531fd937569b3dc59adaf971ef50c93333f071a9f88d7c132c99        21d673ca-93ee-0e8d-8ffb-5ec6f3e8cdad sudph
  ├──02342b0e0f7f74b4787d91eda08f89ca026d64a06a7f5ce68ec58feb0920315fc0          116f7ff5-0ba8-065d-849e-b34df00e7bb8 dmsg
  ├──031362086b3a28b6478cfafa1bf532eb6667618c60dace899013f441d7d2398388          b344e857-3f43-0b7a-9e2d-0dac2d13dfc1 dmsg
  ├──037b2bcad07ba4d730629f17dbc04b89e18a04f8b3f2d5d21177863ac626b7b9a2          57af8a21-fde8-0d03-9c38-518130f2bf1a dmsg
  ├──03cd1e41e585ad65071f6359a594d20284ed4678078c96776adbef59fcc665db25          2f2ad75d-bdd1-0db5-afc0-9b70ffcef1b5 dmsg
  └──02e1b363839e8928873d5fd2cef203692a354ff558350f55da0a20539bb2a750db          a2548610-0139-0fdc-85b1-3a8b716ba031 dmsg

└─┬0225d6f0030f9a103d06eb8132c73d531e8d7af00595692eebab3af47ed8ff49b8
  └──02a3630a7d0139598a5d3e1a22d48c80056675b1d02e979802af961b2cee435b64          8696a04d-7335-0d21-89d1-73135fef86c0 sudph

└─┬0289342f296294b61528593738f412e84166e221524a0a3496b92d31c4c758e897
  └──032fa1e48db7ab264d82436d5db44359375d8b0f318c1f0f54fea4cee23553ffea          a9078fd3-c9fe-038a-b709-fc80a2cab0b2 sudph

└─┬029e724c1f40cb3820b13b5de7a5949fa8ea439a1757f964895b8940db406ab374
  └──02d521b19f7f241f0badf0b4b2175c1df58d2bfccb599250dfa9b0ec7703e263f2          8e67c55b-c6da-080a-89be-376cbc90c82c sudph

└─┬029f53eb858ccd35b2c0c9a962e840eccca69fce1f9ab3494f2b5aa56175209555
  └──03dae4bc9157c8fe1725af08578d434212d276ff236818e0f44d98869467e139c3          1c6e88e3-588c-08d3-a198-c4fa61bd79ac sudph

└─┬02c53b7f8c90ccf560189781a9c1102d9180bbf2a98fb2b7b3d3f676eca791a29e
  └──0308eab700596d5997f00ff5d2b136570adfc268768300a9014a958e13fa0e172f          9e29f962-6e29-030f-8363-1c76f8aeee43 dmsg

└─┬03e28296193f5ca2e4d4e14fd672b7fb3a0f514430730007e9f0c91793cce6c58c
  └──03fc50d50df9fddff1a57ac4120e830d6b6728f0eced2f6aa4843e4be61eaa79fe          dffa0043-9b87-0a78-8c7a-c24f150a275f sudph

```

Note: it's critically important to filter the list to only show transports from online visors with the `-g` flag for `skywire cli tp tree`