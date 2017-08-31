
   if(CommonUtil.isWifi(getActivity())){  //判断是否为wifi状态，如果是自动播放
             jcVideoPlayerStandard.startPlayLogic();
             **jcVideoPlayerStandard.onVideoSizeChanged();**
         }
根据这个方法，修改里面固定宽高比，
 @Override
    public void onVideoSizeChanged() {
        Log.i(TAG, "onVideoSizeChanged " + " [" + this.hashCode() + "] ");
        DisplayMetrics dm = getResources().getDisplayMetrics();
        int  width = dm.widthPixels;
        int mVideoWidth = width;
        int mVideoHeight =(width*211)/375;
//        int mVideoWidth = JCMediaManager.instance().currentVideoWidth;
//        int mVideoHeight = JCMediaManager.instance().currentVideoHeight;
        if (mVideoWidth != 0 && mVideoHeight != 0) {
            JCMediaManager.textureView.setVideoSize(new Point(mVideoWidth, mVideoHeight));
        }
    }
适配屏幕大小的宽高比，然后设置点击放大或缩小全屏按钮，找到里面的方法，再次设置
else if (i == R.id.fullscreen) {
            Log.i(TAG, "onClick fullscreen [" + this.hashCode() + "] ");
            if (currentState == CURRENT_STATE_AUTO_COMPLETE) return;
            if (currentScreen == SCREEN_WINDOW_FULLSCREEN) {
                //quit fullscreen
                backPress();
                **onVideoSizeChanged();**
            } else {
                Log.d(TAG, "toFullscreenActivity [" + this.hashCode() + "] ");
                onEvent(JCBuriedPoint.ON_ENTER_FULLSCREEN);
                startWindowFullscreen();
              **  onVideoSizeChanged();**
            }
        } 