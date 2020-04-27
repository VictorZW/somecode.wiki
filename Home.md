<script>
      (function () {
        function setHTMLFontSize() {
          var htmlFontSize = (document.documentElement.clientWidth / 750 * 100) + 'px';
          var bodyFontSize = '16px';
          var styleText = 'html{font-size:' + htmlFontSize + '!important;}body{font-size:' + bodyFontSize + '!important;}';
          var styleDom = document.getElementById('remroot');
          if (styleDom) {
            styleDom.innerHTML = styleText;
          } else {
            styleDom = document.createElement('style');
            styleDom.id = 'remroot';
            styleDom.innerHTML = styleText;
            document.getElementsByTagName('head')[0].appendChild(styleDom);
          }
        }
        if (document.documentElement.clientWidth) {
          setHTMLFontSize();
        }
        window.addEventListener('resize', function () {
          setHTMLFontSize();
        });
        if (!window.Promise) {
          document.writeln('<script src="https://as.alipayobjects.com/g/component/es6-promise/3.2.2/es6-promise.min.js"' + '><' + '/' + 'script>');
        }
      })();
    </script>



<script>
(function () {
  var classPlus = '';
  var ua = navigator.userAgent.toLowerCase();
  var iOS = /(iphone|ipad|ipod|ios)/i.test(ua);
  var iPhoneX = /iphone/gi.test(ua) && (screen.height / screen.width >= 2);

  classPlus += iOS ? 'ios' : 'android';
  classPlus += iPhoneX ? ' iPhoneX' : '';
  document.documentElement.className = classPlus;

})();
</script>