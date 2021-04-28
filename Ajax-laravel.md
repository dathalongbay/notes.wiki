Welcome to the notes wiki!
```
jQuery("#submit-config-booking").on('click', function (){

            jQuery.ajax({
                headers: {
                    'X-CSRF-TOKEN': '<?=csrf_token()?>'
                },
                url : '{{ action('Admin\Bookings\Booking@checkStoreTableRestaurantAjax') }}',
                type : 'POST',
                data: jQuery("form[name='storeTableRestaurant']").serializeArray(),
               // contentType : 'json',
                success : function(res) {
                    console.log(res);
                    console.log(res.duplicate);
                    console.log(res.msg);

                    if (res.duplicate == 0) {
                        jQuery("form[name='storeTableRestaurant']").submit();
                    } else {
                        Swal.fire({
                            icon: 'error',
                            title: 'Có lỗi xảy ra...',
                            text: res.msg,
                        })
                    }

                },
                error : function (x, y, z) {

                }
            });
        });
```
