```
function date_time_picker_limit_booking() {
                jQuery('input.start_time').datetimepicker({
                    format : 'YYYY-MM-DD HH:mm',
                    useCurrent : true,
                    minDate : '<?php echo e(date('Y-m-d')); ?>',
                    icons : {
                        up: "fa fa-chevron-circle-up",
                        down: "fa fa-chevron-circle-down",
                        next: 'fa fa-chevron-circle-right',
                        previous: 'fa fa-chevron-circle-left',
                        time: 'fa fa-clock-o',
                        date: 'fa fa-calendar-check-o',
                        today: 'fa fa-clock-o',
                        clear: 'fa fa-trash-o',
                        close: 'fa fa-times-circle-o'
                    }
                }).on('dp.change', function(e){

                });

                jQuery('input.end_time').datetimepicker({
                    format : 'YYYY-MM-DD HH:mm',
                    icons : {
                        up: "fa fa-chevron-circle-up",
                        down: "fa fa-chevron-circle-down",
                        next: 'fa fa-chevron-circle-right',
                        previous: 'fa fa-chevron-circle-left',
                        time: 'fa fa-clock-o',
                        date: 'fa fa-calendar-check-o',
                        today: 'fa fa-clock-o',
                        clear: 'fa fa-trash-o',
                        close: 'fa fa-times-circle-o'
                    }
                }).on('dp.change', function(e){

                });
            }

            date_time_picker_limit_booking();
```