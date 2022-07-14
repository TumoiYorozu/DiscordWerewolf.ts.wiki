discord.js v13 ではバグにより、複数人がボイスチャットで喋ると Bot が落ちてしまうことがあります。（問題が起きない場合もあるようです）

その時、例えば以下のようなメッセージが表示されます。
```
opus_decoder Err TypeError: The compressed data passed is corrupted
～
audioStream Err Error [ERR_STREAM_PUSH_AFTER_EOF]: stream.push() after EOF
～
opus_decoder Err TypeError: The compressed data passed is corrupted
```

これは既知の discord.js のバグであり、現在この修正が提案されています。

https://github.com/discordjs/discord.js/pull/8277

恐らくこの修正が承認されても、discord.js 本体に統合されるのは時間がかかるでしょう。


もし不具合があった場合は、`tsc` コマンドを行った後に生成される
`node_modules/@discordjs/voice/dist/index.js`
の 1289 行目付近の `parsePacket` 関数を、以下のように手動修正すると治ります。
```js
  parsePacket(buffer, mode, nonce2, secretKey) {
    let packet = this.decrypt(buffer, mode, nonce2, secretKey);
    if (!packet)
      return;
    if (packet[0] === 190 && packet[1] === 222) {
      const headerExtensionLength = packet.readUInt16BE(2);
      packet = packet.subarray(4 + 4 * headerExtensionLength);
    }
    return packet;
  }
```