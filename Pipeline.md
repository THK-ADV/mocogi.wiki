```scala
// WebHookController => GitFilesDownloadActor => Broker => ModuleCompendiumPublisher (
//                                                            ModuleCompendiumParser: String -> (MetadataParserService => MetadataValidator, ContentParser) -> ModuleCompendium
//                                                            ModuleCompendiumSubscribers: ModuleCompendium -> ModuleCompendiumPrintingActor // public/ap1.html
//                                                                                                             ModuleCompendiumPublishActor // kafka json stream
//                                                                                                             MetadataDatabaseActor // ModuleCompendium => Metadata => DB
//                                                         )
//                                                      => CoreSubscriber

// Broker
//  Map[String, List[ParsingValidator]]
//  ModuleCompendiumParser: ParsingValidator
//  CoreDataParser: ParsingValidator
// ParsingValidator[A]
//   parser: Parser[A]
//   validator: Validator[A]
//   parse(input: String): Future[Validation[A]]
// WebHookController => GitFilesDownloadActor => Broker => ModuleCompendiumParsingValidator => List[ModuleCompendiumSubscriber]
//                                                      => CoreDataParsingValidator         => List[CoreDataSubscriber]
```