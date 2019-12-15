<ol>
	<li>
		<p><strong>ISO8583 parsers</strong></p>
		<p>Parser model implementarion, preference page and view for configuration</p>
		<p>Related clases:</p> 
		<ul>
			<li><strong>AbstractMessageParser</strong> abstract class for iso-message parse (each parse create a Message object), childs: DiscoverParser, MasterCardParser, NacionalParser, TpvParser, VisaParser</li>
			<li><strong>AbstractFieldParser</strong> abstract class for iso-field parse, childs: FixedFieldParser, VarFieldParser, TrimFixedFieldParser, TrimVarFieldParser
			</li>
			<li><strong>ParserPage</strong> parser preference page class for configure parsers</li>
			<li><strong>FieldDefinitionPage</strong> field preference page class for configure the parsers fields</li>
			<li><strong>FieldDefinitionView</strong> field view class for configure the parsers fields</li>
		</ul>
	</li>
	<li>
		<p><strong>Sockets</strong></p>
		<p>Model for socket iso-communication, preference page for configuration and view for connection</p>
		<p>Related clases:</p> 
		<ul>
			<li><strong>Socket</strong> entity for socket connection, each socket has
			<ol>
				<li><strong>Address</strong></li>
				<li><strong>Port</strong></li>
				<li><strong>Adapter</strong> class for read/write byte-iso-message from java.net.Socket, example: MliExclusiveAdapter, MliInclusiveAdapter, MliVisaExclusiveAdapter
				</li>
				<li><strong>Parser</strong> class for Parse iso-message (Message)</li>
				<li><strong>Simulator</strong> class for simulate responses/requests</li>
			</ol>
			</li>
			<li><strong>SocketConnection</strong> abstract class for stablish connection via java.net.Socket, this class read/write byte-iso-message via adapter, childs: SocketConnectionClient, SocketConnectionServer</li>
			<li><strong>Messenger</strong> this class models a iso-message (Message) comminication, each messenger has associate a SocketConnection, chids: MessengerAcquirer, MessengerIssuer</li>
			<li><strong>SocketPage</strong> socket preference page for socket configuration</li>
			<li><strong>SocketView</strong> socket view for socket connection</li>
		</ul>
	</li>
	<li>
		<p><strong>Simulators</strong></p>
		<p>Model for simulators and preference page for configuration</p>
		<p>Related clases:</p> 
		<ul>
			<li><strong>ISimulator</strong> interface for simulators, each simulator has associated N-SimulatorMessage via MTI, implementations: SimulatorAcquirer, SimulatorIssuer</li>
			<li><strong>SimulatorMessage</strong> a specific simulator for a MTI-Message each SimulatorMessage has associated N-SimulatorField</li>
			<li><strong>SimulatorField</strong> abstract class for simulate a field of message</li>
			<li><strong>SimulatorPage</strong> simulator preference page class for configure simulators</li>
		</ul>
	</li>
	<li>
		<p><strong>UseCases</strong></p>
		<p>Model for use case, UseCaseEditor, Job for useCase Execution</p>
		<p>Related clases:</p> 
		<ul>
			<li><strong>UseCase</strong> entity for modelate an use case</li>
			<li><strong>UseCaseExecutor</strong> class for use case execution</li>
			<li><strong>UseCaseJob</strong> an extension of org.eclipse.core.runtime.jobsJob, a job can execute N-UseCaseExecutor</li>
		</ul>
	</li>
</ol>

<p><strong>Third-party librares:</strong></p>

<ul>
	<li><strong>GSON</strong>&nbsp;used for JSON manipulation</li>
	<li><strong>ORMLITE</strong>&nbsp;used for persist field formats, sockets and other information</li>
	<li><strong>POI</strong>&nbsp;used for create excel reports</li>
	<li><strong>JCRAFT</strong>&nbsp;used for ftp connections (download remote files over a FTP server)</li>
	<li><a href="https://github.com/boothen/Json-Eclipse-Plugin"><strong>Json-Eclipse-Plugin</strong></a>&nbsp;is extended by Use Case Editor</li>
</ul>