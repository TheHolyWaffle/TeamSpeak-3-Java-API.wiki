<!DOCTYPE html>
<html>
<head>
</head>
<body>
  <h1><a name="faq">Frequently Asked Questions</a></h1>

  <h2>Connecting</h2>
  <ul>
    <li><a href="#why-cant-i-connect-to-the-server">Why can't I connect to the server?</a></li>
    <li><a href="#ts3connectionfailedexception">Why am I getting a TS3ConnectionFailedException?</a></li>
    <li><a href="#what-is-the-difference-between-a-voice-and-a-query-port">What is the difference between a voice and a query port?</a></li>
    <li><a href="#how-do-i-create-a-server-query-login">How do I create a Server Query login?</a></li>
  </ul>
  
  <h2>Server Events</h2>
  <ul>
    <li><a href="#why-cant-i-listen-to-channel-chat-for-all-channels">Why can't I listen to channel chat for <i>all</i> channels?</a></li>
    <li><a href="#why-am-i-getting-a-command-error-by-calling-getclientinfo-on-a-clientleaveevent">Why am I getting a command error by calling getClientInfo() on a ClientLeveEvent?</a></li>
    <li><a href="#what-is-the-difference-between-an-events-client-and-invoker">What is the difference between an event's client and invoker?</a></li>
  </ul>
  
  <h2>Client Objects / Information</h2>
  <ul>
    <li><a href="#why-does-clientleaveevent-provide-getclientid-but-not-getclientuniqueid-or-getclientnickname">Why does ClientLeaveEvent only provide getClientId(), but not getClientUniqueId() or getClientNickname()?</a></li>
    <li><a href="#whats-the-difference-between-a-client-id-a-database-id-and-a-unique-id">What's the difference between a Client ID, a Database ID, and a Unique ID?</a></li>
  </ul>
  
  <!-- CONNECTING -->
  <h2>Connecting</h2>
  <h3>
    <a name="why-cant-i-connect-to-the-server">Why can't I connect to the server?</a>
  </h3>
  <p>
    Coming soon!
  </p>
  
  <h3>
    <a name="ts3connectionfailedexception">Why am I getting a TS3ConnectionFailedException?</a>
  </h3>
  <p>
    Coming soon!
  </p>
  
  <h3>
    <a name="what-is-the-difference-between-a-voice-and-a-query-port">What is the difference between a voice and a query port?</a>
  </h3>
  <p>
    The voice port is the port used for clients to connect to the server. Typically, a server's address is "www.xxx.yyy.zzz:1234" or "www.domain.com:1234," where the 1234 represents the voice port (default 9987) used to connect via client. The query port (default 10011) is the port used by query accounts to connect via Telnet. If your server is through a host, there's a chance your query is not the default. If that is the case, your host should let you know what your query port is when you receive your server. Otherwise, you can only find your query port within the "server.ini" file.
  </p>
  
  <h3>
    <a name="how-do-i-create-a-server-query-login">How do I create a Server Query login?</a>
  </h3>
  <p>
    While connected to a TeamSpeak server through a client, go to "Tools" along the menu bar and select "ServerQuery Login" to initiate the dialog. Once open, input the name you wish your query to log in with and click "OK." <br />
    The next screen will display both the name and the password your query will use to connect. <br />
    <br />
    <b>Note that any query created will share its UID with the client that created it.</b><br />
    This issue is especially pronounced when privately messaging users from the query while the target user has an existing private conversation active with the creator.
  </p>
  <a href="#faq">Back to Top</a>
  <!-- SERVER EVENTS -->
  <h2>Server Events</h2>
  <h3>
    <a name="why-cant-i-listen-to-channel-chat-for-all-channels">Why can't I listen to channel chat for <i>all</i> channels?</a>
  </h3>
  <p>
    First, it helps to understand that a query is essentially a <i>text-only client</i>. Like a normal client, your query can only be present in a single channel (and by extension, a single channel's chat) at a time.
  </p>
  
  <h3>
    <a name="why-am-i-getting-a-command-error-by-calling-getclientinfo-on-a-clientleaveevent">Why am I getting a command error by calling getClientInfo() on a ClientLeveEvent?</a>
  </h3>
  <p>
    Coming soon!
  </p>
  
  <h3>
    <a name="what-is-the-difference-between-an-events-client-and-invoker">What is the difference between an event's client and invoker?</a>
  </h3>
  <p>
    The invoker is the person <i>causing</i> the event to be triggered, while the client is the person being <i>affected</i> by the event. In the example of a ClientLeaveEvent triggered by kicking a client, the person being affected (the client) is the person <i>leaving</i> while the person causing the event (the invoker) is the person <i>kicking</i> the victim. If someone left of their own volition, they are still the client; there is just no invoker.
  </p>
  <a href="#faq">Back to Top</a>
  <!-- CLIENT OBJECTS / INFORMATION -->
  <h2>Client Objects / Information</h2>
  <h3>
    <a name="why-does-clientleaveevent-provide-getclientid-but-not-getclientuniqueid-or-getclientnickname">Why does ClientLeaveEvent only provide getClientId(), but not getClientUniqueId() or getClientNickname()?</a>
  </h3>
  <p>
    Coming soon!
  </p>
  
  <h3>
    <a name="whats-the-difference-between-a-client-id-a-database-id-and-a-unique-id">What's the difference between a Client ID, a Database ID, and a Unique ID?</a>
  </h3>
  <p>
    Coming soon!
  </p>
  <a href="#faq">Back to Top</a>
</body>
</html>