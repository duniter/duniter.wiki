
uCoin-dev
------------------
Node.JS
------------------



------------------------------------------------------------------------------
                      SOFTWARE STRUCTURE
------------------------------------------------------------------------------

/ucoin

    # -------------------------------------------------------- APP

    /app

    # -------------------------------------------------------- app CONTROLLERS

        /controllers/
           node.js                         ----------> Controller Node                             : ( HTTP requests : /node/* )
           network.js                      ----------> Controller Network                          : ( HTTP requests : /network/* )
           wot.js                          ----------> Controller WoT                              : ( HTTP requests : /wot/* )
           blockchain.js                   ----------> Controller Blockchain                       : ( HTTP requests : /blockchain/* )
           transactions.js                 ----------> Controller Transactions                     : ( HTTP requests : /tx/* )
           uds.js                          ----------> Controller UDs                              : ( HTTP requests : /ud/* )

    # -------------------------------------------------------- app LIB

        /lib/dal/
              fileDAL.js                   ----------> Lib. D.A.L.                                 : Data Access Layer _ 1300 lines

              fileDAL/
                  AbstractCFS.js           ----------> Core File System                            : To write to the local database ?
                  AbstractLoki.js          ----------> Temporary memory                            :
                  BlockDAL.js              ----------> D.A.L. Block                                :
                  CertDAL.js               ----------> D.A.L. Cert.                                :
                  IdentityDAL.js           ----------> D.A.L. Identity                             :
                  IndicatorsDAL.js         ----------> D.A.L. Indicator                            :
                  LinksDAL.js              ----------> D.A.L. Links                                :
                  MembershipDAL.js         ----------> D.A.L. Membership                           :
                  PeerDAL.js               ----------> D.A.L. Peer                                 :
                  SourcesDAL.js            ----------> D.A.L. Sources                              :
                  TxsDAL.js                ----------> D.A.L. Txs                                  :
                  confDAL.js               ----------> D.A.L. conf.                                :
                  statDAL.js               ----------> D.A.L. stat                                 :

			  /lib/entity/
				    block.js                       ----------> Entity Block                                :
				    certification.js               ----------> Entity Certification                        :
				    configuration.js               ----------> Entity Configuration                        :
				    identity.js                    ----------> Entity Identity                             :
				    link.js                        ----------> Entity Link                                 :
				    membership.js                  ----------> Entity Membership                           :
				    merkle.js                      ----------> Entity Merkle                               :
				    peer.js                        ----------> Entity Peer                                 :
				    source.js                      ----------> Entity Source                               :
				    stat.js                        ----------> Entity Stat                                 :
				    transaction.js                 ----------> Entity Transaction                          :

			  /lib/http/http400.js               ----------> HTTP Error 400                              :

		    /lib/streams/parsers/doc/
						GenericParser.js               ----------> Lib. Streams Parsers Doc. GenericParser     :   -> See description into it
						block.js                       ----------> Lib. Streams Parsers Doc. Block             :   -> See description into it
						identity.js                    ----------> Lib. Streams Parsers Doc. Identity          :   -> See description into it
						index.js                       ----------> Lib. Streams Parsers Doc. Index             : 15 lines
						membership.js                  ----------> Lib. Streams Parsers Doc. Membership        :
						peer.js                        ----------> Lib. Streams Parsers Doc. Peer              :
						revocation.js                  ----------> Lib. Streams Parsers Doc. Revocation        :
						transaction.js                 ----------> Lib. Streams Parsers Doc. Transaction       :

        /lib/steams/parsers/http2raw.js    ----------> Lib. Streams Parsers HTTP2raw               :    -> See description into it  ( 142 lines )

        /lib/streams/
				    bma.js                         ----------> Lib. Streams BMA                            : functions : listenInterface() , listenWebSocket()
				    jsoner.js                      ----------> Lib. Streams JSONer                         : Formats data to the JSON format ?
				    multicaster.js                 ----------> Lib. Streams Multicaster                    : functions "Send data" ?
				    router.js                      ----------> Lib. Streams Router                         :      -> See description into it

        /lib/
            constants.js                   ----------> Lib. constants definition
            cfs.js                         ----------> Lib. Core File System                       : To write to the local database ?
			      blockchainContext.js           ----------> Lib. blockchain Context                     :     -> See description into it ( 800 lines )
			      blockchainDao.js               ----------> Lib. blockchain DAO                         :     -> See description into it
			      common.js                      ----------> Lib. common                                 : only module.exports defined
			      crypto.js                      ----------> Lib. crypto                                 : Handles crypto functions
			      globalValidator.js             ----------> Lib. globalValidator                        :     -> See description into it ( 1400 lines )
			      localValidator.js              ----------> Lib. local validator                        :     -> See description into it ( 800 lines )
			      hexstrdump.js                  ----------> Lib. hexa str dump                          : module.exports only defined
			      proof.js                       ----------> Lib. proof                                  :    -> See description into it
			      signature.js                   ----------> Lib. signature                              : Uses Crypto/crypto.sign
			      split.js                       ----------> Lib. split                                  : 3 lines
			      sync.js                        ----------> Lib. sync                                   :     -> See description into it
			      trim.js                        ----------> Lib. trim                                   : 2 lines
            dos2unix.js                    ----------> Lib. DOS 2 Unix                             : ( 30 lines )
			      unix2dos.js                    ----------> Lib. Unix 2 DOS                             : ( 30 lines )
			      upnp.js                        ----------> Lib. UPnP                                   : openPort() ( 70 lines )
			      wizard.js                      ----------> Lib. wizard                                 :     -> See description into it
			      logger.js                      ----------> Lib. Logs                                   : Handles logs ?
			      rawer.js                       ----------> Lib. rawer                                  : Formats to ?
            base58.js                      ----------> Lib. Base58                                 : Encoding
			      base64.js                      ----------> Lib. Base64                                 : Encoding
			      simpleLineExtract.js           ----------> Lib. simpleLineExtract                      : module.exports only defined
            multipleLinesExtract.js        ----------> Lib. multipleLinesExtract                   : module.exports only defined  ( 5 lines )
			      md5.js                         ----------> Lib. MD5                                    : crypto instructions ( 5 lines )

      # -------------------------------------------------------- app SERVICE

		    /service/
            BlockchainService.js           ----------> Service BlockchainService                   : 1600 lines
            HTTPService.js                 ----------> Service HTTPService                         : 15 lines
			      IdentityService.js             ----------> Service IdentityService                     :     -> See description into it
			      MembershipService.js           ----------> Service MembershipService                   :     -> See description into it
			      MerkleService.js               ----------> Service MerkleService                       : Extract of leaves, a leaf
			      ParametersService.js           ----------> Service ParametersService                   :     -> See description into it
			      PeeringService.js              ----------> Service PeeringService                      :     -> See description into it
			      TransactionsService.js         ----------> Service TransactionsService                 :     -> See description into it

      # -------------------------------------------------------- END app
      # ----------------------------------------------------




      # -------------------------------------------------------- Binary files

      /bin/
		      sha1
		      ucoind




      # -------------------------------------------------------- Logs files

      /conf/
		      logs.json                        ---------- >   Logs of the running program




      # -------------------------------------------------------- Doc. files

      /doc/
		      HTTP_API.md
		      Protocol.md
		      architecture.md
		      Manual-config.md




      # -------------------------------------------------------- 0ther files

	    /public/
		      favicon.ico




      # -------------------------------------------------------- Docker files

	    /share/docker/
		      run.sh                           ---------- >
		      setup.sh                         ---------- >




      # -------------------------------------------------------- TEST


	    /test/dal/dal.js                     ---------- >

      /test/data/membership/cat            ---------- >
	    /test/data/peering/
				    cat.peering                    ---------- >
				    ubot1.peering                  ---------- >
				    ubot1.status                   ---------- >
      /test/data/block.js                  ---------- >

      /test/fast/block/
				  block_format.js                  ---------- >
				  block_global.js                  ---------- >
				  block_local.js                   ---------- >
	    /test/fast/crypto/crypto.js          ---------- >
	    /test/fast/merkle.js                 ---------- >
	    /test/fast/peering.js                ---------- >

      /test/integration/scenarios/
				  certifications.js		             ---------- >
				  malformed-documents.js		       ---------- >
				  new-community-4-members.js		   ---------- >
				  transactions.js		               ---------- >
				  wot-lockup.js		                 ---------- >
	    /test/integration/tools/
				  node.js		                       ---------- >
				  user.js		                       ---------- >
				  wallet.js		                     ---------- >
      /test/integration/
          branches.js                      ---------- >
          branches2.js                     ---------- >
			    fowarding.js		                 ---------- >
			    http_api.js		                   ---------- >
			    tests.js		                     ---------- >

	    /test/medium/
			    peerserver.disabled		           ---------- >
			    routing.disabled		             ---------- >

	    /test/eslint.js		                   ---------- >	Code Lint ? (tests?)


      # -------------------------------------------------------- END test


	    .eslintrc		                        ---------- >	Configuration ESLint ? (tests?)

      index.js		                        ---------- >	Lance le server.js
	    server.js		                        ---------- >	Début du programme

      Dockerfile		                      ---------- >	Configuration Docker
	    .travis.yml		                      ---------- >	informations nodeJS
	    .gitignore		                      ---------- >	Configuration Git
	    package.json		                    ---------- >	Information sur l'application : Dependencies, author, repository, scripts, name, version, engines, description, keywords, license, bin_dir
	    LICENSE		                          ---------- >	Licence
	    README.md		                        ---------- >	README


------------------------------------------------------------------------------
------------------------------------------------------------------------------
