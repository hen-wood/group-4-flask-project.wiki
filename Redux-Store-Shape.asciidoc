Discord Store Shape:

Store = {
  Session: {},
  User: {
      userId,
      username,
      email
    },
<br />
  Servers: {
      serverId: {
          serverName
      },
},
<br />
  Server: {
      serverId,
      name,
      code,
      modId,
      Memberships: {
          serverId,
          userId
      },
    },
<br />
  Channels: {
      channelId :{
          channelName,
          serverId
   },
},
<br />
  Channel: {
      channelId,
      serverId,
      name,
      description
},
<br />
  ChannelComments: {
      channelId: {
          channelCommentsId
      },
}
<br />
  ChannelComment: {
      channelCommentId: 
      userId,
      channelId,
      content
    },
<br />
  DirectChannel: {
      directChannelId : {
          userOneName,
          userTwoName
       },
},
<br />
  DirectComment: {
      directCommentId: {
          userId,
          directChannelId,
          content
      },
    },
<br />
};