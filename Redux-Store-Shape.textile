Discord Store Shape:

Store = {
  Session: {},
  User: {
      userId,
      username,
      email
    },
  Servers: {
      serverId: {
          serverName
      },
},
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
  Channels: {
      channelId :{
          channelName,
          serverId
   },

},
  Channel: {
      channelId,
      serverId,
      name,
      description
},

  ChannelComments: {
      channelId: {
          channelCommentsId
      },
}
  ChannelComment: {
      channelCommentId: 
      userId,
      channelId,
      content
    },

  DirectChannel: {
      directChannelId : {
          userOneName,
          userTwoName
       },
},
  DirectComment: {
      directCommentId: {
          userId,
          directChannelId,
          content
      },
    },

};