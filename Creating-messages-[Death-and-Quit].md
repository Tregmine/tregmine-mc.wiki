By default, there are no death or quit messages and an error will be sent in chat if a player dies or quits. To insert messages, you must insert rows into the misc_message table. Here are examples:

`INSERT INTO \`misc_message\` (\`message_type\`, \`message_value\`) VALUES ('INSULT', 'y u always dying');`
`INSERT INTO \`misc_message\` (\`message_type\`, \`message_value\`) VALUES ('QUIT', 'did we SAY you could leave??');`

DO NOT modify the front values as they will be skipped if they do not have those values. Color formatting is not available at this time.