	<input type="text" name="basic_example_1" id="basic_example_1" value="" />
    
    
	<link rel="stylesheet" media="all" type="text/css" href="jquery-ui-timepicker-addon.css" />
    <script type="text/javascript" src="jquery-ui-timepicker-addon.js"></script>
        
	<script type="text/javascript">
    $(function(){
        $('#basic_example_1').datetimepicker({
        	"timeText":"时间","hourText":"小时","minuteText":"分钟","currentText":"当前时间","closeText":"关闭","minDateTime":new Date()
		});
    });
    </script>