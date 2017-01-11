1>------ Build started: Project: opencv_python, Configuration: Debug x64 ------
1>Build started 2017-01-12 오전 1:37:59.
1>Building with tools version "12.0".
1>Target "_CheckForInvalidConfigurationAndPlatform" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (entry point):
1>Task "Error" skipped, due to false condition; ( '$(_InvalidConfigurationError)' == 'true' ) was evaluated as ( '' == 'true' ).
1>Task "Warning" skipped, due to false condition; ( '$(_InvalidConfigurationWarning)' == 'true' ) was evaluated as ( '' == 'true' ).
1>Using "Message" task from assembly "Microsoft.Build.Tasks.v12.0, Version=12.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a".
1>Task "Message"
1>  Configuration=Debug
1>Done executing task "Message".
1>Task "Message"
1>  Platform=x64
1>Done executing task "Message".
1>Task "Error" skipped, due to false condition; ('$(OutDir)' != '' and !HasTrailingSlash('$(OutDir)')) was evaluated as ('C:\OpenCV\OpenCV-2.2.0\build_x64\lib\Debug\' != '' and !HasTrailingSlash('C:\OpenCV\OpenCV-2.2.0\build_x64\lib\Debug\')).
1>Task "Error" skipped, due to false condition; ('$(BaseIntermediateOutputPath)' != '' and !HasTrailingSlash('$(BaseIntermediateOutputPath)')) was evaluated as ('obj\' != '' and !HasTrailingSlash('obj\')).
1>Task "Error" skipped, due to false condition; ('$(IntermediateOutputPath)' != '' and !HasTrailingSlash('$(IntermediateOutputPath)')) was evaluated as ('opencv_python.dir\Debug\' != '' and !HasTrailingSlash('opencv_python.dir\Debug\')).
1>Done building target "_CheckForInvalidConfigurationAndPlatform" in project "opencv_python.vcxproj".
1>Target "_PrepareForBuild" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.BuildSteps.Targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "Build" depends on it):
1>Task "CreateItem" skipped, due to false condition; ('%(CustomBuild.IncludeFileToTool)'!='') was evaluated as (''!='').
1>Done building target "_PrepareForBuild" in project "opencv_python.vcxproj".
1>Target "_PrepareForReferenceResolution" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "ResolveReferences" depends on it):
1>Task "Message" skipped, due to false condition; ('$(_REFERENCE_DEBUG)'=='true') was evaluated as (''=='true').
1>Done building target "_PrepareForReferenceResolution" in project "opencv_python.vcxproj".
1>Target "ComputeCrtSDKReference" skipped, due to false condition; ('@(ClCompile)'!='' and '$(WindowsAppContainer)'=='true' and '$(UseCrtSDKReference)' != 'false') was evaluated as ('C:\OpenCV\OpenCV-2.2.0\modules\python\cv.cpp'!='' and 'false'=='true' and '' != 'false').
1>Target "BeforeResolveReferences" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "ResolveReferences" depends on it):
1>Done building target "BeforeResolveReferences" in project "opencv_python.vcxproj".
1>Target "AssignProjectConfiguration" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "ResolveReferences" depends on it):
1>Using "AssignProjectConfiguration" task from assembly "Microsoft.Build.Tasks.v12.0, Version=12.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a".
1>Task "AssignProjectConfiguration"
1>  Project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/ZERO_CHECK.vcxproj" has been assigned the "Debug|x64" configuration.
1>  Project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/modules/calib3d/opencv_calib3d.vcxproj" has been assigned the "Debug|x64" configuration.
1>  Project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/modules/contrib/opencv_contrib.vcxproj" has been assigned the "Debug|x64" configuration.
1>  Project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/modules/core/opencv_core.vcxproj" has been assigned the "Debug|x64" configuration.
1>  Project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/modules/features2d/opencv_features2d.vcxproj" has been assigned the "Debug|x64" configuration.
1>  Project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/modules/flann/opencv_flann.vcxproj" has been assigned the "Debug|x64" configuration.
1>  Project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/modules/highgui/opencv_highgui.vcxproj" has been assigned the "Debug|x64" configuration.
1>  Project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/modules/imgproc/opencv_imgproc.vcxproj" has been assigned the "Debug|x64" configuration.
1>  Project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/3rdparty/lapack/opencv_lapack.vcxproj" has been assigned the "Debug|x64" configuration.
1>  Project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/modules/legacy/opencv_legacy.vcxproj" has been assigned the "Debug|x64" configuration.
1>  Project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/modules/ml/opencv_ml.vcxproj" has been assigned the "Debug|x64" configuration.
1>  Project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/modules/objdetect/opencv_objdetect.vcxproj" has been assigned the "Debug|x64" configuration.
1>  Project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/modules/video/opencv_video.vcxproj" has been assigned the "Debug|x64" configuration.
1>  Project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/3rdparty/zlib/zlib.vcxproj" has been assigned the "Debug|x64" configuration.
1>Done executing task "AssignProjectConfiguration".
1>Done building target "AssignProjectConfiguration" in project "opencv_python.vcxproj".
1>Target "AssignProjectConfiguration" skipped. Previously built successfully.
1>Target "_SplitProjectReferencesByFileExistence" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "ResolveProjectReferences" depends on it):
1>Using "ResolveNonMSBuildProjectOutput" task from assembly "Microsoft.Build.Tasks.v12.0, Version=12.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a".
1>Task "ResolveNonMSBuildProjectOutput"
1>  Resolving project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/ZERO_CHECK.vcxproj".
1>  Project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/ZERO_CHECK.vcxproj" has not been resolved.
1>  Resolving project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/modules/calib3d/opencv_calib3d.vcxproj".
1>  Project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/modules/calib3d/opencv_calib3d.vcxproj" has not been resolved.
1>  Resolving project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/modules/contrib/opencv_contrib.vcxproj".
1>  Project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/modules/contrib/opencv_contrib.vcxproj" has not been resolved.
1>  Resolving project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/modules/core/opencv_core.vcxproj".
1>  Project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/modules/core/opencv_core.vcxproj" has not been resolved.
1>  Resolving project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/modules/features2d/opencv_features2d.vcxproj".
1>  Project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/modules/features2d/opencv_features2d.vcxproj" has not been resolved.
1>  Resolving project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/modules/flann/opencv_flann.vcxproj".
1>  Project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/modules/flann/opencv_flann.vcxproj" has not been resolved.
1>  Resolving project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/modules/highgui/opencv_highgui.vcxproj".
1>  Project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/modules/highgui/opencv_highgui.vcxproj" has not been resolved.
1>  Resolving project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/modules/imgproc/opencv_imgproc.vcxproj".
1>  Project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/modules/imgproc/opencv_imgproc.vcxproj" has not been resolved.
1>  Resolving project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/3rdparty/lapack/opencv_lapack.vcxproj".
1>  Project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/3rdparty/lapack/opencv_lapack.vcxproj" has not been resolved.
1>  Resolving project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/modules/legacy/opencv_legacy.vcxproj".
1>  Project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/modules/legacy/opencv_legacy.vcxproj" has not been resolved.
1>  Resolving project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/modules/ml/opencv_ml.vcxproj".
1>  Project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/modules/ml/opencv_ml.vcxproj" has not been resolved.
1>  Resolving project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/modules/objdetect/opencv_objdetect.vcxproj".
1>  Project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/modules/objdetect/opencv_objdetect.vcxproj" has not been resolved.
1>  Resolving project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/modules/video/opencv_video.vcxproj".
1>  Project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/modules/video/opencv_video.vcxproj" has not been resolved.
1>  Resolving project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/3rdparty/zlib/zlib.vcxproj".
1>  Project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/3rdparty/zlib/zlib.vcxproj" has not been resolved.
1>Done executing task "ResolveNonMSBuildProjectOutput".
1>Done building target "_SplitProjectReferencesByFileExistence" in project "opencv_python.vcxproj".
1>Target "_RemoveNameMetadataFromProjectReferenceItems" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "ResolveProjectReferences" depends on it):
1>Done building target "_RemoveNameMetadataFromProjectReferenceItems" in project "opencv_python.vcxproj".
1>Target "ResolveProjectReferences" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "ResolveReferences" depends on it):
1>Using "MSBuild" task from assembly "Microsoft.Build.Tasks.v12.0, Version=12.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a".
1>Task "MSBuild"
1>  Global Properties:
1>    Configuration=Debug
1>    Platform=x64
1>Building with tools version "12.0".
1>Target "_CheckForInvalidConfigurationAndPlatform" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\ZERO_CHECK.vcxproj" (entry point):
1>Task "Error" skipped, due to false condition; ( '$(_InvalidConfigurationError)' == 'true' ) was evaluated as ( '' == 'true' ).
1>Task "Warning" skipped, due to false condition; ( '$(_InvalidConfigurationWarning)' == 'true' ) was evaluated as ( '' == 'true' ).
1>Task "Message"
1>  Configuration=Debug
1>Done executing task "Message".
1>Task "Message"
1>  Platform=x64
1>Done executing task "Message".
1>Task "Error" skipped, due to false condition; ('$(OutDir)' != '' and !HasTrailingSlash('$(OutDir)')) was evaluated as ('C:\OpenCV\OpenCV-2.2.0\build_x64\x64\Debug\' != '' and !HasTrailingSlash('C:\OpenCV\OpenCV-2.2.0\build_x64\x64\Debug\')).
1>Task "Error" skipped, due to false condition; ('$(BaseIntermediateOutputPath)' != '' and !HasTrailingSlash('$(BaseIntermediateOutputPath)')) was evaluated as ('obj\' != '' and !HasTrailingSlash('obj\')).
1>Task "Error" skipped, due to false condition; ('$(IntermediateOutputPath)' != '' and !HasTrailingSlash('$(IntermediateOutputPath)')) was evaluated as ('x64\Debug\ZERO_CHECK\' != '' and !HasTrailingSlash('x64\Debug\ZERO_CHECK\')).
1>Done building target "_CheckForInvalidConfigurationAndPlatform" in project "ZERO_CHECK.vcxproj".
1>Target "_PrepareForReferenceResolution" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\ZERO_CHECK.vcxproj" (target "GetTargetPath" depends on it):
1>Task "Message" skipped, due to false condition; ('$(_REFERENCE_DEBUG)'=='true') was evaluated as (''=='true').
1>Done building target "_PrepareForReferenceResolution" in project "ZERO_CHECK.vcxproj".
1>Target "GetResolvedWinMD" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\ZERO_CHECK.vcxproj" (target "GetTargetPath" depends on it):
1>Done building target "GetResolvedWinMD" in project "ZERO_CHECK.vcxproj".
1>Target "GetTargetPath" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\ZERO_CHECK.vcxproj" (entry point):
1>Done building target "GetTargetPath" in project "ZERO_CHECK.vcxproj".
1>Building with tools version "12.0".
1>Target "_CheckForInvalidConfigurationAndPlatform" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\calib3d\opencv_calib3d.vcxproj" (entry point):
1>Task "Error" skipped, due to false condition; ( '$(_InvalidConfigurationError)' == 'true' ) was evaluated as ( '' == 'true' ).
1>Task "Warning" skipped, due to false condition; ( '$(_InvalidConfigurationWarning)' == 'true' ) was evaluated as ( '' == 'true' ).
1>Task "Message"
1>  Configuration=Debug
1>Done executing task "Message".
1>Task "Message"
1>  Platform=x64
1>Done executing task "Message".
1>Task "Error" skipped, due to false condition; ('$(OutDir)' != '' and !HasTrailingSlash('$(OutDir)')) was evaluated as ('C:\OpenCV\OpenCV-2.2.0\build_x64\bin\Debug\' != '' and !HasTrailingSlash('C:\OpenCV\OpenCV-2.2.0\build_x64\bin\Debug\')).
1>Task "Error" skipped, due to false condition; ('$(BaseIntermediateOutputPath)' != '' and !HasTrailingSlash('$(BaseIntermediateOutputPath)')) was evaluated as ('obj\' != '' and !HasTrailingSlash('obj\')).
1>Task "Error" skipped, due to false condition; ('$(IntermediateOutputPath)' != '' and !HasTrailingSlash('$(IntermediateOutputPath)')) was evaluated as ('opencv_calib3d.dir\Debug\' != '' and !HasTrailingSlash('opencv_calib3d.dir\Debug\')).
1>Done building target "_CheckForInvalidConfigurationAndPlatform" in project "opencv_calib3d.vcxproj".
1>Target "_PrepareForReferenceResolution" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\calib3d\opencv_calib3d.vcxproj" (target "GetTargetPath" depends on it):
1>Task "Message" skipped, due to false condition; ('$(_REFERENCE_DEBUG)'=='true') was evaluated as (''=='true').
1>Done building target "_PrepareForReferenceResolution" in project "opencv_calib3d.vcxproj".
1>Target "GetResolvedWinMD" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\calib3d\opencv_calib3d.vcxproj" (target "GetTargetPath" depends on it):
1>Done building target "GetResolvedWinMD" in project "opencv_calib3d.vcxproj".
1>Target "GetTargetPath" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\calib3d\opencv_calib3d.vcxproj" (entry point):
1>Done building target "GetTargetPath" in project "opencv_calib3d.vcxproj".
1>Building with tools version "12.0".
1>Target "_CheckForInvalidConfigurationAndPlatform" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\zlib\zlib.vcxproj" (entry point):
1>Task "Error" skipped, due to false condition; ( '$(_InvalidConfigurationError)' == 'true' ) was evaluated as ( '' == 'true' ).
1>Task "Warning" skipped, due to false condition; ( '$(_InvalidConfigurationWarning)' == 'true' ) was evaluated as ( '' == 'true' ).
1>Task "Message"
1>  Configuration=Debug
1>Done executing task "Message".
1>Task "Message"
1>  Platform=x64
1>Done executing task "Message".
1>Task "Error" skipped, due to false condition; ('$(OutDir)' != '' and !HasTrailingSlash('$(OutDir)')) was evaluated as ('C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\lib\Debug\' != '' and !HasTrailingSlash('C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\lib\Debug\')).
1>Task "Error" skipped, due to false condition; ('$(BaseIntermediateOutputPath)' != '' and !HasTrailingSlash('$(BaseIntermediateOutputPath)')) was evaluated as ('obj\' != '' and !HasTrailingSlash('obj\')).
1>Task "Error" skipped, due to false condition; ('$(IntermediateOutputPath)' != '' and !HasTrailingSlash('$(IntermediateOutputPath)')) was evaluated as ('zlib.dir\Debug\' != '' and !HasTrailingSlash('zlib.dir\Debug\')).
1>Done building target "_CheckForInvalidConfigurationAndPlatform" in project "zlib.vcxproj".
1>Target "_PrepareForReferenceResolution" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\zlib\zlib.vcxproj" (target "GetTargetPath" depends on it):
1>Task "Message" skipped, due to false condition; ('$(_REFERENCE_DEBUG)'=='true') was evaluated as (''=='true').
1>Done building target "_PrepareForReferenceResolution" in project "zlib.vcxproj".
1>Target "GetResolvedWinMD" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\zlib\zlib.vcxproj" (target "GetTargetPath" depends on it):
1>Done building target "GetResolvedWinMD" in project "zlib.vcxproj".
1>Target "GetTargetPath" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\zlib\zlib.vcxproj" (entry point):
1>Done building target "GetTargetPath" in project "zlib.vcxproj".
1>Building with tools version "12.0".
1>Target "_CheckForInvalidConfigurationAndPlatform" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\video\opencv_video.vcxproj" (entry point):
1>Task "Error" skipped, due to false condition; ( '$(_InvalidConfigurationError)' == 'true' ) was evaluated as ( '' == 'true' ).
1>Task "Warning" skipped, due to false condition; ( '$(_InvalidConfigurationWarning)' == 'true' ) was evaluated as ( '' == 'true' ).
1>Task "Message"
1>  Configuration=Debug
1>Done executing task "Message".
1>Task "Message"
1>  Platform=x64
1>Done executing task "Message".
1>Task "Error" skipped, due to false condition; ('$(OutDir)' != '' and !HasTrailingSlash('$(OutDir)')) was evaluated as ('C:\OpenCV\OpenCV-2.2.0\build_x64\bin\Debug\' != '' and !HasTrailingSlash('C:\OpenCV\OpenCV-2.2.0\build_x64\bin\Debug\')).
1>Building with tools version "12.0".
1>_CheckForInvalidConfigurationAndPlatform:
1>Task "Error" skipped, due to false condition; ('$(BaseIntermediateOutputPath)' != '' and !HasTrailingSlash('$(BaseIntermediateOutputPath)')) was evaluated as ('obj\' != '' and !HasTrailingSlash('obj\')).
1>Task "Error" skipped, due to false condition; ('$(IntermediateOutputPath)' != '' and !HasTrailingSlash('$(IntermediateOutputPath)')) was evaluated as ('opencv_video.dir\Debug\' != '' and !HasTrailingSlash('opencv_video.dir\Debug\')).
1>Target "_CheckForInvalidConfigurationAndPlatform" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\contrib\opencv_contrib.vcxproj" (entry point):
1>Task "Error" skipped, due to false condition; ( '$(_InvalidConfigurationError)' == 'true' ) was evaluated as ( '' == 'true' ).
1>Done building target "_CheckForInvalidConfigurationAndPlatform" in project "opencv_video.vcxproj".
1>_CheckForInvalidConfigurationAndPlatform:
1>Task "Warning" skipped, due to false condition; ( '$(_InvalidConfigurationWarning)' == 'true' ) was evaluated as ( '' == 'true' ).
1>Using "Message" task from assembly "Microsoft.Build.Tasks.v12.0, Version=12.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a".
1>Target "_PrepareForReferenceResolution" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\video\opencv_video.vcxproj" (target "GetTargetPath" depends on it):
1>Task "Message" skipped, due to false condition; ('$(_REFERENCE_DEBUG)'=='true') was evaluated as (''=='true').
1>Task "Message"
1>Done building target "_PrepareForReferenceResolution" in project "opencv_video.vcxproj".
1>_CheckForInvalidConfigurationAndPlatform:
1>  Configuration=Debug
1>Done executing task "Message".
1>Target "GetResolvedWinMD" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\video\opencv_video.vcxproj" (target "GetTargetPath" depends on it):
1>Done building target "GetResolvedWinMD" in project "opencv_video.vcxproj".
1>Task "Message"
1>  Platform=x64
1>Target "GetTargetPath" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\video\opencv_video.vcxproj" (entry point):
1>Done building target "GetTargetPath" in project "opencv_video.vcxproj".
1>Done executing task "Message".
1>Task "Error" skipped, due to false condition; ('$(OutDir)' != '' and !HasTrailingSlash('$(OutDir)')) was evaluated as ('C:\OpenCV\OpenCV-2.2.0\build_x64\bin\Debug\' != '' and !HasTrailingSlash('C:\OpenCV\OpenCV-2.2.0\build_x64\bin\Debug\')).
1>Task "Error" skipped, due to false condition; ('$(BaseIntermediateOutputPath)' != '' and !HasTrailingSlash('$(BaseIntermediateOutputPath)')) was evaluated as ('obj\' != '' and !HasTrailingSlash('obj\')).
1>Task "Error" skipped, due to false condition; ('$(IntermediateOutputPath)' != '' and !HasTrailingSlash('$(IntermediateOutputPath)')) was evaluated as ('opencv_contrib.dir\Debug\' != '' and !HasTrailingSlash('opencv_contrib.dir\Debug\')).
1>Done building target "_CheckForInvalidConfigurationAndPlatform" in project "opencv_contrib.vcxproj".
1>Target "_PrepareForReferenceResolution" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\contrib\opencv_contrib.vcxproj" (target "GetTargetPath" depends on it):
1>Task "Message" skipped, due to false condition; ('$(_REFERENCE_DEBUG)'=='true') was evaluated as (''=='true').
1>Done building target "_PrepareForReferenceResolution" in project "opencv_contrib.vcxproj".
1>Target "GetResolvedWinMD" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\contrib\opencv_contrib.vcxproj" (target "GetTargetPath" depends on it):
1>Done building target "GetResolvedWinMD" in project "opencv_contrib.vcxproj".
1>Target "GetTargetPath" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\contrib\opencv_contrib.vcxproj" (entry point):
1>Done building target "GetTargetPath" in project "opencv_contrib.vcxproj".
1>Building with tools version "12.0".
1>Target "_CheckForInvalidConfigurationAndPlatform" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\flann\opencv_flann.vcxproj" (entry point):
1>Task "Error" skipped, due to false condition; ( '$(_InvalidConfigurationError)' == 'true' ) was evaluated as ( '' == 'true' ).
1>Task "Warning" skipped, due to false condition; ( '$(_InvalidConfigurationWarning)' == 'true' ) was evaluated as ( '' == 'true' ).
1>Using "Message" task from assembly "Microsoft.Build.Tasks.v12.0, Version=12.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a".
1>Task "Message"
1>  Configuration=Debug
1>Done executing task "Message".
1>Task "Message"
1>  Platform=x64
1>Done executing task "Message".
1>Task "Error" skipped, due to false condition; ('$(OutDir)' != '' and !HasTrailingSlash('$(OutDir)')) was evaluated as ('C:\OpenCV\OpenCV-2.2.0\build_x64\bin\Debug\' != '' and !HasTrailingSlash('C:\OpenCV\OpenCV-2.2.0\build_x64\bin\Debug\')).
1>Task "Error" skipped, due to false condition; ('$(BaseIntermediateOutputPath)' != '' and !HasTrailingSlash('$(BaseIntermediateOutputPath)')) was evaluated as ('obj\' != '' and !HasTrailingSlash('obj\')).
1>Task "Error" skipped, due to false condition; ('$(IntermediateOutputPath)' != '' and !HasTrailingSlash('$(IntermediateOutputPath)')) was evaluated as ('opencv_flann.dir\Debug\' != '' and !HasTrailingSlash('opencv_flann.dir\Debug\')).
1>Done building target "_CheckForInvalidConfigurationAndPlatform" in project "opencv_flann.vcxproj".
1>Target "_PrepareForReferenceResolution" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\flann\opencv_flann.vcxproj" (target "GetTargetPath" depends on it):
1>Task "Message" skipped, due to false condition; ('$(_REFERENCE_DEBUG)'=='true') was evaluated as (''=='true').
1>Done building target "_PrepareForReferenceResolution" in project "opencv_flann.vcxproj".
1>Target "GetResolvedWinMD" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\flann\opencv_flann.vcxproj" (target "GetTargetPath" depends on it):
1>Done building target "GetResolvedWinMD" in project "opencv_flann.vcxproj".
1>Target "GetTargetPath" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\flann\opencv_flann.vcxproj" (entry point):
1>Done building target "GetTargetPath" in project "opencv_flann.vcxproj".
1>Building with tools version "12.0".
1>Target "_CheckForInvalidConfigurationAndPlatform" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\features2d\opencv_features2d.vcxproj" (entry point):
1>Task "Error" skipped, due to false condition; ( '$(_InvalidConfigurationError)' == 'true' ) was evaluated as ( '' == 'true' ).
1>Task "Warning" skipped, due to false condition; ( '$(_InvalidConfigurationWarning)' == 'true' ) was evaluated as ( '' == 'true' ).
1>Using "Message" task from assembly "Microsoft.Build.Tasks.v12.0, Version=12.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a".
1>Task "Message"
1>  Configuration=Debug
1>Done executing task "Message".
1>Task "Message"
1>  Platform=x64
1>Done executing task "Message".
1>Task "Error" skipped, due to false condition; ('$(OutDir)' != '' and !HasTrailingSlash('$(OutDir)')) was evaluated as ('C:\OpenCV\OpenCV-2.2.0\build_x64\bin\Debug\' != '' and !HasTrailingSlash('C:\OpenCV\OpenCV-2.2.0\build_x64\bin\Debug\')).
1>Task "Error" skipped, due to false condition; ('$(BaseIntermediateOutputPath)' != '' and !HasTrailingSlash('$(BaseIntermediateOutputPath)')) was evaluated as ('obj\' != '' and !HasTrailingSlash('obj\')).
1>Task "Error" skipped, due to false condition; ('$(IntermediateOutputPath)' != '' and !HasTrailingSlash('$(IntermediateOutputPath)')) was evaluated as ('opencv_features2d.dir\Debug\' != '' and !HasTrailingSlash('opencv_features2d.dir\Debug\')).
1>Building with tools version "12.0".
1>Done building target "_CheckForInvalidConfigurationAndPlatform" in project "opencv_features2d.vcxproj".
1>Target "_CheckForInvalidConfigurationAndPlatform" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\lapack\opencv_lapack.vcxproj" (entry point):
1>Task "Error" skipped, due to false condition; ( '$(_InvalidConfigurationError)' == 'true' ) was evaluated as ( '' == 'true' ).
1>Task "Warning" skipped, due to false condition; ( '$(_InvalidConfigurationWarning)' == 'true' ) was evaluated as ( '' == 'true' ).
1>Using "Message" task from assembly "Microsoft.Build.Tasks.v12.0, Version=12.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a".
1>Task "Message"
1>  Configuration=Debug
1>Target "_PrepareForReferenceResolution" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\features2d\opencv_features2d.vcxproj" (target "GetTargetPath" depends on it):
1>Task "Message" skipped, due to false condition; ('$(_REFERENCE_DEBUG)'=='true') was evaluated as (''=='true').
1>Done executing task "Message".
1>Task "Message"
1>Done building target "_PrepareForReferenceResolution" in project "opencv_features2d.vcxproj".
1>_CheckForInvalidConfigurationAndPlatform:
1>  Platform=x64
1>Done executing task "Message".
1>Target "GetResolvedWinMD" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\features2d\opencv_features2d.vcxproj" (target "GetTargetPath" depends on it):
1>Done building target "GetResolvedWinMD" in project "opencv_features2d.vcxproj".
1>_CheckForInvalidConfigurationAndPlatform:
1>Task "Error" skipped, due to false condition; ('$(OutDir)' != '' and !HasTrailingSlash('$(OutDir)')) was evaluated as ('C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\lib\Debug\' != '' and !HasTrailingSlash('C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\lib\Debug\')).
1>Task "Error" skipped, due to false condition; ('$(BaseIntermediateOutputPath)' != '' and !HasTrailingSlash('$(BaseIntermediateOutputPath)')) was evaluated as ('obj\' != '' and !HasTrailingSlash('obj\')).
1>Target "GetTargetPath" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\features2d\opencv_features2d.vcxproj" (entry point):
1>Done building target "GetTargetPath" in project "opencv_features2d.vcxproj".
1>_CheckForInvalidConfigurationAndPlatform:
1>Task "Error" skipped, due to false condition; ('$(IntermediateOutputPath)' != '' and !HasTrailingSlash('$(IntermediateOutputPath)')) was evaluated as ('opencv_lapack.dir\Debug\' != '' and !HasTrailingSlash('opencv_lapack.dir\Debug\')).
1>Done building target "_CheckForInvalidConfigurationAndPlatform" in project "opencv_lapack.vcxproj".
1>Target "_PrepareForReferenceResolution" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\lapack\opencv_lapack.vcxproj" (target "GetTargetPath" depends on it):
1>Task "Message" skipped, due to false condition; ('$(_REFERENCE_DEBUG)'=='true') was evaluated as (''=='true').
1>Done building target "_PrepareForReferenceResolution" in project "opencv_lapack.vcxproj".
1>Target "GetResolvedWinMD" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\lapack\opencv_lapack.vcxproj" (target "GetTargetPath" depends on it):
1>Done building target "GetResolvedWinMD" in project "opencv_lapack.vcxproj".
1>Target "GetTargetPath" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\lapack\opencv_lapack.vcxproj" (entry point):
1>Done building target "GetTargetPath" in project "opencv_lapack.vcxproj".
1>Building with tools version "12.0".
1>Target "_CheckForInvalidConfigurationAndPlatform" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\imgproc\opencv_imgproc.vcxproj" (entry point):
1>Task "Error" skipped, due to false condition; ( '$(_InvalidConfigurationError)' == 'true' ) was evaluated as ( '' == 'true' ).
1>Task "Warning" skipped, due to false condition; ( '$(_InvalidConfigurationWarning)' == 'true' ) was evaluated as ( '' == 'true' ).
1>Using "Message" task from assembly "Microsoft.Build.Tasks.v12.0, Version=12.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a".
1>Task "Message"
1>  Configuration=Debug
1>Done executing task "Message".
1>Task "Message"
1>  Platform=x64
1>Done executing task "Message".
1>Task "Error" skipped, due to false condition; ('$(OutDir)' != '' and !HasTrailingSlash('$(OutDir)')) was evaluated as ('C:\OpenCV\OpenCV-2.2.0\build_x64\bin\Debug\' != '' and !HasTrailingSlash('C:\OpenCV\OpenCV-2.2.0\build_x64\bin\Debug\')).
1>Task "Error" skipped, due to false condition; ('$(BaseIntermediateOutputPath)' != '' and !HasTrailingSlash('$(BaseIntermediateOutputPath)')) was evaluated as ('obj\' != '' and !HasTrailingSlash('obj\')).
1>Task "Error" skipped, due to false condition; ('$(IntermediateOutputPath)' != '' and !HasTrailingSlash('$(IntermediateOutputPath)')) was evaluated as ('opencv_imgproc.dir\Debug\' != '' and !HasTrailingSlash('opencv_imgproc.dir\Debug\')).
1>Done building target "_CheckForInvalidConfigurationAndPlatform" in project "opencv_imgproc.vcxproj".
1>Target "_PrepareForReferenceResolution" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\imgproc\opencv_imgproc.vcxproj" (target "GetTargetPath" depends on it):
1>Task "Message" skipped, due to false condition; ('$(_REFERENCE_DEBUG)'=='true') was evaluated as (''=='true').
1>Done building target "_PrepareForReferenceResolution" in project "opencv_imgproc.vcxproj".
1>Target "GetResolvedWinMD" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\imgproc\opencv_imgproc.vcxproj" (target "GetTargetPath" depends on it):
1>Done building target "GetResolvedWinMD" in project "opencv_imgproc.vcxproj".
1>Target "GetTargetPath" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\imgproc\opencv_imgproc.vcxproj" (entry point):
1>Done building target "GetTargetPath" in project "opencv_imgproc.vcxproj".
1>Building with tools version "12.0".
1>Target "_CheckForInvalidConfigurationAndPlatform" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\ml\opencv_ml.vcxproj" (entry point):
1>Task "Error" skipped, due to false condition; ( '$(_InvalidConfigurationError)' == 'true' ) was evaluated as ( '' == 'true' ).
1>Task "Warning" skipped, due to false condition; ( '$(_InvalidConfigurationWarning)' == 'true' ) was evaluated as ( '' == 'true' ).
1>Using "Message" task from assembly "Microsoft.Build.Tasks.v12.0, Version=12.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a".
1>Task "Message"
1>  Configuration=Debug
1>Done executing task "Message".
1>Task "Message"
1>  Platform=x64
1>Done executing task "Message".
1>Task "Error" skipped, due to false condition; ('$(OutDir)' != '' and !HasTrailingSlash('$(OutDir)')) was evaluated as ('C:\OpenCV\OpenCV-2.2.0\build_x64\bin\Debug\' != '' and !HasTrailingSlash('C:\OpenCV\OpenCV-2.2.0\build_x64\bin\Debug\')).
1>Task "Error" skipped, due to false condition; ('$(BaseIntermediateOutputPath)' != '' and !HasTrailingSlash('$(BaseIntermediateOutputPath)')) was evaluated as ('obj\' != '' and !HasTrailingSlash('obj\')).
1>Task "Error" skipped, due to false condition; ('$(IntermediateOutputPath)' != '' and !HasTrailingSlash('$(IntermediateOutputPath)')) was evaluated as ('opencv_ml.dir\Debug\' != '' and !HasTrailingSlash('opencv_ml.dir\Debug\')).
1>Done building target "_CheckForInvalidConfigurationAndPlatform" in project "opencv_ml.vcxproj".
1>Target "_PrepareForReferenceResolution" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\ml\opencv_ml.vcxproj" (target "GetTargetPath" depends on it):
1>Task "Message" skipped, due to false condition; ('$(_REFERENCE_DEBUG)'=='true') was evaluated as (''=='true').
1>Done building target "_PrepareForReferenceResolution" in project "opencv_ml.vcxproj".
1>Target "GetResolvedWinMD" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\ml\opencv_ml.vcxproj" (target "GetTargetPath" depends on it):
1>Done building target "GetResolvedWinMD" in project "opencv_ml.vcxproj".
1>Target "GetTargetPath" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\ml\opencv_ml.vcxproj" (entry point):
1>Done building target "GetTargetPath" in project "opencv_ml.vcxproj".
1>Building with tools version "12.0".
1>Target "_CheckForInvalidConfigurationAndPlatform" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\legacy\opencv_legacy.vcxproj" (entry point):
1>Task "Error" skipped, due to false condition; ( '$(_InvalidConfigurationError)' == 'true' ) was evaluated as ( '' == 'true' ).
1>Task "Warning" skipped, due to false condition; ( '$(_InvalidConfigurationWarning)' == 'true' ) was evaluated as ( '' == 'true' ).
1>Using "Message" task from assembly "Microsoft.Build.Tasks.v12.0, Version=12.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a".
1>Task "Message"
1>  Configuration=Debug
1>Done executing task "Message".
1>Task "Message"
1>  Platform=x64
1>Done executing task "Message".
1>Task "Error" skipped, due to false condition; ('$(OutDir)' != '' and !HasTrailingSlash('$(OutDir)')) was evaluated as ('C:\OpenCV\OpenCV-2.2.0\build_x64\bin\Debug\' != '' and !HasTrailingSlash('C:\OpenCV\OpenCV-2.2.0\build_x64\bin\Debug\')).
1>Task "Error" skipped, due to false condition; ('$(BaseIntermediateOutputPath)' != '' and !HasTrailingSlash('$(BaseIntermediateOutputPath)')) was evaluated as ('obj\' != '' and !HasTrailingSlash('obj\')).
1>Task "Error" skipped, due to false condition; ('$(IntermediateOutputPath)' != '' and !HasTrailingSlash('$(IntermediateOutputPath)')) was evaluated as ('opencv_legacy.dir\Debug\' != '' and !HasTrailingSlash('opencv_legacy.dir\Debug\')).
1>Done building target "_CheckForInvalidConfigurationAndPlatform" in project "opencv_legacy.vcxproj".
1>Target "_PrepareForReferenceResolution" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\legacy\opencv_legacy.vcxproj" (target "GetTargetPath" depends on it):
1>Task "Message" skipped, due to false condition; ('$(_REFERENCE_DEBUG)'=='true') was evaluated as (''=='true').
1>Done building target "_PrepareForReferenceResolution" in project "opencv_legacy.vcxproj".
1>Target "GetResolvedWinMD" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\legacy\opencv_legacy.vcxproj" (target "GetTargetPath" depends on it):
1>Done building target "GetResolvedWinMD" in project "opencv_legacy.vcxproj".
1>Target "GetTargetPath" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\legacy\opencv_legacy.vcxproj" (entry point):
1>Done building target "GetTargetPath" in project "opencv_legacy.vcxproj".
1>Building with tools version "12.0".
1>Target "_CheckForInvalidConfigurationAndPlatform" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\highgui\opencv_highgui.vcxproj" (entry point):
1>Task "Error" skipped, due to false condition; ( '$(_InvalidConfigurationError)' == 'true' ) was evaluated as ( '' == 'true' ).
1>Task "Warning" skipped, due to false condition; ( '$(_InvalidConfigurationWarning)' == 'true' ) was evaluated as ( '' == 'true' ).
1>Using "Message" task from assembly "Microsoft.Build.Tasks.v12.0, Version=12.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a".
1>Task "Message"
1>  Configuration=Debug
1>Done executing task "Message".
1>Task "Message"
1>  Platform=x64
1>Done executing task "Message".
1>Task "Error" skipped, due to false condition; ('$(OutDir)' != '' and !HasTrailingSlash('$(OutDir)')) was evaluated as ('C:\OpenCV\OpenCV-2.2.0\build_x64\bin\Debug\' != '' and !HasTrailingSlash('C:\OpenCV\OpenCV-2.2.0\build_x64\bin\Debug\')).
1>Task "Error" skipped, due to false condition; ('$(BaseIntermediateOutputPath)' != '' and !HasTrailingSlash('$(BaseIntermediateOutputPath)')) was evaluated as ('obj\' != '' and !HasTrailingSlash('obj\')).
1>Task "Error" skipped, due to false condition; ('$(IntermediateOutputPath)' != '' and !HasTrailingSlash('$(IntermediateOutputPath)')) was evaluated as ('opencv_highgui.dir\Debug\' != '' and !HasTrailingSlash('opencv_highgui.dir\Debug\')).
1>Done building target "_CheckForInvalidConfigurationAndPlatform" in project "opencv_highgui.vcxproj".
1>Target "_PrepareForReferenceResolution" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\highgui\opencv_highgui.vcxproj" (target "GetTargetPath" depends on it):
1>Task "Message" skipped, due to false condition; ('$(_REFERENCE_DEBUG)'=='true') was evaluated as (''=='true').
1>Done building target "_PrepareForReferenceResolution" in project "opencv_highgui.vcxproj".
1>Target "GetResolvedWinMD" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\highgui\opencv_highgui.vcxproj" (target "GetTargetPath" depends on it):
1>Done building target "GetResolvedWinMD" in project "opencv_highgui.vcxproj".
1>Target "GetTargetPath" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\highgui\opencv_highgui.vcxproj" (entry point):
1>Done building target "GetTargetPath" in project "opencv_highgui.vcxproj".
1>Building with tools version "12.0".
1>Target "_CheckForInvalidConfigurationAndPlatform" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\core\opencv_core.vcxproj" (entry point):
1>Task "Error" skipped, due to false condition; ( '$(_InvalidConfigurationError)' == 'true' ) was evaluated as ( '' == 'true' ).
1>Task "Warning" skipped, due to false condition; ( '$(_InvalidConfigurationWarning)' == 'true' ) was evaluated as ( '' == 'true' ).
1>Using "Message" task from assembly "Microsoft.Build.Tasks.v12.0, Version=12.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a".
1>Task "Message"
1>  Configuration=Debug
1>Done executing task "Message".
1>Task "Message"
1>  Platform=x64
1>Done executing task "Message".
1>Task "Error" skipped, due to false condition; ('$(OutDir)' != '' and !HasTrailingSlash('$(OutDir)')) was evaluated as ('C:\OpenCV\OpenCV-2.2.0\build_x64\bin\Debug\' != '' and !HasTrailingSlash('C:\OpenCV\OpenCV-2.2.0\build_x64\bin\Debug\')).
1>Task "Error" skipped, due to false condition; ('$(BaseIntermediateOutputPath)' != '' and !HasTrailingSlash('$(BaseIntermediateOutputPath)')) was evaluated as ('obj\' != '' and !HasTrailingSlash('obj\')).
1>Task "Error" skipped, due to false condition; ('$(IntermediateOutputPath)' != '' and !HasTrailingSlash('$(IntermediateOutputPath)')) was evaluated as ('opencv_core.dir\Debug\' != '' and !HasTrailingSlash('opencv_core.dir\Debug\')).
1>Done building target "_CheckForInvalidConfigurationAndPlatform" in project "opencv_core.vcxproj".
1>Building with tools version "12.0".
1>Target "_PrepareForReferenceResolution" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\core\opencv_core.vcxproj" (target "GetTargetPath" depends on it):
1>Task "Message" skipped, due to false condition; ('$(_REFERENCE_DEBUG)'=='true') was evaluated as (''=='true').
1>Target "_CheckForInvalidConfigurationAndPlatform" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\objdetect\opencv_objdetect.vcxproj" (entry point):
1>Task "Error" skipped, due to false condition; ( '$(_InvalidConfigurationError)' == 'true' ) was evaluated as ( '' == 'true' ).
1>Done building target "_PrepareForReferenceResolution" in project "opencv_core.vcxproj".
1>_CheckForInvalidConfigurationAndPlatform:
1>Task "Warning" skipped, due to false condition; ( '$(_InvalidConfigurationWarning)' == 'true' ) was evaluated as ( '' == 'true' ).
1>Using "Message" task from assembly "Microsoft.Build.Tasks.v12.0, Version=12.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a".
1>Target "GetResolvedWinMD" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\core\opencv_core.vcxproj" (target "GetTargetPath" depends on it):
1>Done building target "GetResolvedWinMD" in project "opencv_core.vcxproj".
1>Task "Message"
1>Target "GetTargetPath" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\core\opencv_core.vcxproj" (entry point):
1>Done building target "GetTargetPath" in project "opencv_core.vcxproj".
1>_CheckForInvalidConfigurationAndPlatform:
1>  Configuration=Debug
1>Done executing task "Message".
1>Task "Message"
1>  Platform=x64
1>Done executing task "Message".
1>Task "Error" skipped, due to false condition; ('$(OutDir)' != '' and !HasTrailingSlash('$(OutDir)')) was evaluated as ('C:\OpenCV\OpenCV-2.2.0\build_x64\bin\Debug\' != '' and !HasTrailingSlash('C:\OpenCV\OpenCV-2.2.0\build_x64\bin\Debug\')).
1>Task "Error" skipped, due to false condition; ('$(BaseIntermediateOutputPath)' != '' and !HasTrailingSlash('$(BaseIntermediateOutputPath)')) was evaluated as ('obj\' != '' and !HasTrailingSlash('obj\')).
1>Task "Error" skipped, due to false condition; ('$(IntermediateOutputPath)' != '' and !HasTrailingSlash('$(IntermediateOutputPath)')) was evaluated as ('opencv_objdetect.dir\Debug\' != '' and !HasTrailingSlash('opencv_objdetect.dir\Debug\')).
1>Done building target "_CheckForInvalidConfigurationAndPlatform" in project "opencv_objdetect.vcxproj".
1>Target "_PrepareForReferenceResolution" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\objdetect\opencv_objdetect.vcxproj" (target "GetTargetPath" depends on it):
1>Task "Message" skipped, due to false condition; ('$(_REFERENCE_DEBUG)'=='true') was evaluated as (''=='true').
1>Done building target "_PrepareForReferenceResolution" in project "opencv_objdetect.vcxproj".
1>Target "GetResolvedWinMD" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\objdetect\opencv_objdetect.vcxproj" (target "GetTargetPath" depends on it):
1>Done building target "GetResolvedWinMD" in project "opencv_objdetect.vcxproj".
1>Target "GetTargetPath" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\objdetect\opencv_objdetect.vcxproj" (entry point):
1>Done building target "GetTargetPath" in project "opencv_objdetect.vcxproj".
1>Done executing task "MSBuild".
1>Task "MSBuild" skipped, due to false condition; ('%(_MSBuildProjectReferenceExistent.BuildReference)' == 'true' and '@(ProjectReferenceWithConfiguration)' != '' and ('$(BuildingInsideVisualStudio)' == 'true' or '$(BuildProjectReferences)' != 'true') and '$(VisualStudioVersion)' == '10.0' and '@(_MSBuildProjectReferenceExistent)' != '') was evaluated as ('true' == 'true' and 'C:/OpenCV/OpenCV-2.2.0/build_x64/ZERO_CHECK.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/calib3d/opencv_calib3d.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/contrib/opencv_contrib.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/core/opencv_core.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/features2d/opencv_features2d.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/flann/opencv_flann.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/highgui/opencv_highgui.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/imgproc/opencv_imgproc.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/3rdparty/lapack/opencv_lapack.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/legacy/opencv_legacy.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/ml/opencv_ml.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/objdetect/opencv_objdetect.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/video/opencv_video.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/3rdparty/zlib/zlib.vcxproj' != '' and ('true' == 'true' or 'true' != 'true') and '12.0' == '10.0' and 'C:/OpenCV/OpenCV-2.2.0/build_x64/ZERO_CHECK.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/calib3d/opencv_calib3d.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/contrib/opencv_contrib.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/core/opencv_core.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/features2d/opencv_features2d.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/flann/opencv_flann.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/highgui/opencv_highgui.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/imgproc/opencv_imgproc.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/3rdparty/lapack/opencv_lapack.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/legacy/opencv_legacy.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/ml/opencv_ml.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/objdetect/opencv_objdetect.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/video/opencv_video.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/3rdparty/zlib/zlib.vcxproj' != '').
1>Task "MSBuild" skipped, due to false condition; ('%(_MSBuildProjectReferenceExistent.BuildReference)' == 'true' and '@(ProjectReferenceWithConfiguration)' != '' and '$(BuildingInsideVisualStudio)' != 'true' and '$(BuildProjectReferences)' == 'true' and '@(_MSBuildProjectReferenceExistent)' != '') was evaluated as ('true' == 'true' and 'C:/OpenCV/OpenCV-2.2.0/build_x64/ZERO_CHECK.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/calib3d/opencv_calib3d.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/contrib/opencv_contrib.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/core/opencv_core.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/features2d/opencv_features2d.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/flann/opencv_flann.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/highgui/opencv_highgui.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/imgproc/opencv_imgproc.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/3rdparty/lapack/opencv_lapack.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/legacy/opencv_legacy.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/ml/opencv_ml.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/objdetect/opencv_objdetect.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/video/opencv_video.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/3rdparty/zlib/zlib.vcxproj' != '' and 'true' != 'true' and 'true' == 'true' and 'C:/OpenCV/OpenCV-2.2.0/build_x64/ZERO_CHECK.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/calib3d/opencv_calib3d.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/contrib/opencv_contrib.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/core/opencv_core.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/features2d/opencv_features2d.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/flann/opencv_flann.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/highgui/opencv_highgui.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/imgproc/opencv_imgproc.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/3rdparty/lapack/opencv_lapack.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/legacy/opencv_legacy.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/ml/opencv_ml.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/objdetect/opencv_objdetect.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/video/opencv_video.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/3rdparty/zlib/zlib.vcxproj' != '').
1>Task "MSBuild"
1>  Global Properties:
1>    Configuration=Debug
1>    Platform=x64
1>Building with tools version "12.0".
1>Target "_CheckForInvalidConfigurationAndPlatform" skipped. Previously built successfully.
1>Building with tools version "12.0".
1>Building with tools version "12.0".
1>Target "GetNativeManifest" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppCommon.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\calib3d\opencv_calib3d.vcxproj" (entry point):
1>Done building target "GetNativeManifest" in project "opencv_calib3d.vcxproj".
1>Target "_CheckForInvalidConfigurationAndPlatform" skipped. Previously built successfully.
1>Target "_CheckForInvalidConfigurationAndPlatform" skipped. Previously built successfully.
1>Building with tools version "12.0".
1>Target "GetNativeManifest" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppCommon.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\lapack\opencv_lapack.vcxproj" (entry point):
1>Done building target "GetNativeManifest" in project "opencv_lapack.vcxproj".
1>Target "_CheckForInvalidConfigurationAndPlatform" skipped. Previously built successfully.
1>Target "GetNativeManifest" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppCommon.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\features2d\opencv_features2d.vcxproj" (entry point):
1>Done building target "GetNativeManifest" in project "opencv_features2d.vcxproj".
1>Target "GetNativeManifest" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppCommon.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\objdetect\opencv_objdetect.vcxproj" (entry point):
1>Done building target "GetNativeManifest" in project "opencv_objdetect.vcxproj".
1>Building with tools version "12.0".
1>Target "_CheckForInvalidConfigurationAndPlatform" skipped. Previously built successfully.
1>Building with tools version "12.0".
1>Target "_CheckForInvalidConfigurationAndPlatform" skipped. Previously built successfully.
1>Target "GetNativeManifest" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppCommon.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\legacy\opencv_legacy.vcxproj" (entry point):
1>Done building target "GetNativeManifest" in project "opencv_legacy.vcxproj".
1>Building with tools version "12.0".
1>Target "_CheckForInvalidConfigurationAndPlatform" skipped. Previously built successfully.
1>Target "GetNativeManifest" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppCommon.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\zlib\zlib.vcxproj" (entry point):
1>Done building target "GetNativeManifest" in project "zlib.vcxproj".
1>Target "GetNativeManifest" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppCommon.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\imgproc\opencv_imgproc.vcxproj" (entry point):
1>Done building target "GetNativeManifest" in project "opencv_imgproc.vcxproj".
1>Building with tools version "12.0".
1>Target "_CheckForInvalidConfigurationAndPlatform" skipped. Previously built successfully.
1>Building with tools version "12.0".
1>Building with tools version "12.0".
1>Target "_CheckForInvalidConfigurationAndPlatform" skipped. Previously built successfully.
1>Target "_CheckForInvalidConfigurationAndPlatform" skipped. Previously built successfully.
1>Target "GetNativeManifest" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppCommon.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\ZERO_CHECK.vcxproj" (entry point):
1>Done building target "GetNativeManifest" in project "ZERO_CHECK.vcxproj".
1>Target "GetNativeManifest" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppCommon.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\ml\opencv_ml.vcxproj" (entry point):
1>Done building target "GetNativeManifest" in project "opencv_ml.vcxproj".
1>Target "GetNativeManifest" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppCommon.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\highgui\opencv_highgui.vcxproj" (entry point):
1>Done building target "GetNativeManifest" in project "opencv_highgui.vcxproj".
1>Building with tools version "12.0".
1>Target "_CheckForInvalidConfigurationAndPlatform" skipped. Previously built successfully.
1>Target "GetNativeManifest" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppCommon.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\flann\opencv_flann.vcxproj" (entry point):
1>Done building target "GetNativeManifest" in project "opencv_flann.vcxproj".
1>Building with tools version "12.0".
1>Target "_CheckForInvalidConfigurationAndPlatform" skipped. Previously built successfully.
1>Target "GetNativeManifest" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppCommon.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\core\opencv_core.vcxproj" (entry point):
1>Done building target "GetNativeManifest" in project "opencv_core.vcxproj".
1>Building with tools version "12.0".
1>Target "_CheckForInvalidConfigurationAndPlatform" skipped. Previously built successfully.
1>Target "GetNativeManifest" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppCommon.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\contrib\opencv_contrib.vcxproj" (entry point):
1>Done building target "GetNativeManifest" in project "opencv_contrib.vcxproj".
1>Building with tools version "12.0".
1>Target "_CheckForInvalidConfigurationAndPlatform" skipped. Previously built successfully.
1>Target "GetNativeManifest" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppCommon.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\video\opencv_video.vcxproj" (entry point):
1>Done building target "GetNativeManifest" in project "opencv_video.vcxproj".
1>Done executing task "MSBuild".
1>Task "Warning" skipped, due to false condition; ('@(ProjectReferenceWithConfiguration)' != '' and '@(_MSBuildProjectReferenceNonexistent)' != '') was evaluated as ('C:/OpenCV/OpenCV-2.2.0/build_x64/ZERO_CHECK.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/calib3d/opencv_calib3d.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/contrib/opencv_contrib.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/core/opencv_core.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/features2d/opencv_features2d.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/flann/opencv_flann.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/highgui/opencv_highgui.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/imgproc/opencv_imgproc.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/3rdparty/lapack/opencv_lapack.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/legacy/opencv_legacy.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/ml/opencv_ml.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/objdetect/opencv_objdetect.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/video/opencv_video.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/3rdparty/zlib/zlib.vcxproj' != '' and '' != '').
1>Done building target "ResolveProjectReferences" in project "opencv_python.vcxproj".
1>Target "FindInvalidProjectReferences" skipped, due to false condition; ('$(FindInvalidProjectReferences)' == 'true') was evaluated as ('' == 'true').
1>Target "ResolveNativeReferences" skipped, due to false condition; ('@(NativeReference)'!='') was evaluated as (''!='').
1>Target "_PrepareForReferenceResolution" skipped. Previously built successfully.
1>Target "GetFrameworkPaths" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.NetFramework.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "ResolveAssemblyReferences" depends on it):
1>Done building target "GetFrameworkPaths" in project "opencv_python.vcxproj".
1>Target "GetWinFXPath" skipped, due to false condition; (('@(Page)' != '' or '@(ApplicationDefinition)' != '' or '@(Resource)' != '') and ('$(GetWinFXNativePath)' != '' or '$(GetWinFXWoWPath)' != '' )) was evaluated as (('' != '' or '' != '' or '' != '') and ('' != '' or '' != '' )).
1>Target "GetReferenceAssemblyPaths" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "ResolveAssemblyReferences" depends on it):
1>Task "GetReferenceAssemblyPaths" skipped, due to false condition; ('$(TargetFrameworkMoniker)' != '' and ('$(_TargetFrameworkDirectories)' == '' or '$(_FullFrameworkReferenceAssemblyPaths)' == '')) was evaluated as ('' != '' and ('C:\Program Files (x86)\Reference Assemblies\Microsoft\Framework\.NETFramework\v4.0' == '' or 'C:\Program Files (x86)\Reference Assemblies\Microsoft\Framework\.NETFramework\v4.0' == '')).
1>Done building target "GetReferenceAssemblyPaths" in project "opencv_python.vcxproj".
1>Target "SetBuildDefaultEnvironmentVariables" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.Cpp.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "PrepareForBuild" depends on it):
1>Using "SetEnv" task from assembly "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.Build.CppTasks.Common.dll".
1>Task "SetEnv"
1>  PATH=C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\bin\x86_amd64;C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\bin;C:\Program Files (x86)\Windows Kits\8.1\bin\x86;;C:\Program Files (x86)\Microsoft SDKs\Windows\v8.1A\bin\NETFX 4.5.1 Tools;C:\Program Files (x86)\Microsoft Visual Studio 12.0\Common7\Tools\bin;C:\Program Files (x86)\Microsoft Visual Studio 12.0\Common7\tools;C:\Program Files (x86)\Microsoft Visual Studio 12.0\Common7\ide;C:\Program Files (x86)\HTML Help Workshop;;C:\Program Files (x86)\MSBuild\12.0\bin\;C:\Windows\Microsoft.NET\Framework\v4.0.30319\;;C:\Program Files (x86)\Microsoft Visual Studio 12.0\Common7\IDE\CommonExtensions\Microsoft\TeamFoundation\Team Explorer\NativeBinaries/x86;C:\Program Files (x86)\NVIDIA Corporation\PhysX\Common;C:\Perl64\site\bin;C:\Perl64\bin;C:\texlive\2015\bin\win32;C:\Program Files\NOITOM\Axis Neuron\;C:\Windows\system32;C:\Windows;C:\Windows\System32\Wbem;C:\Windows\System32\WindowsPowerShell\v1.0\;C:\Program Files\Microsoft SQL Server\110\Tools\Binn\;C:\Program Files\MATLAB\R2015b\runtime\win64;C:\Program Files\MATLAB\R2015b\bin;C:\Program Files (x86)\EaseUS\Todo Backup\bin;C:\Users\jaejunlee\.dnx\bin;C:\Program Files\Microsoft DNX\Dnvm\;C:\Program Files\Microsoft SQL Server\120\Tools\Binn\;C:\Program Files (x86)\Skype\Phone\;C:\Program Files (x86)\CMake\bin;C:\OpenCV\opencv\build\x64\vc12\bin;C:\WINDOWS\system32;C:\WINDOWS;C:\WINDOWS\System32\Wbem;C:\WINDOWS\System32\WindowsPowerShell\v1.0\;C:\Program Files\Microsoft SQL Server\130\Tools\Binn\;C:\Program Files (x86)\Windows Kits\10\Windows Performance Toolkit\;C:\Program Files\Git\cmd;C:\Python27;C:\Program Files (x86)\Microsoft SQL Server\100\Tools\Binn\;C:\Program Files\Microsoft SQL Server\100\Tools\Binn\;C:\Program Files\Microsoft SQL Server\100\DTS\Binn\;C:\Users\jaejunlee\AppData\Local\Programs\Python\Python35-32\Scripts\;C:\Users\jaejunlee\AppData\Local\Programs\Python\Python35-32\;C:\Program Files\SumatraPDF;C:\Users\jaejunlee\AppData\Local\atom\bin;C:\Users\jaejunlee\AppData\Local\Programs\MiKTeX 2.9\miktex\bin\;C:\Qt\5.5\msvc2013_64\bin;C:\boost\boost_1_59_0\stage\x86\lib;C:\OpenCV\opencv\sources\build\install\x86\vc12\bin;C:\Users\jaejunlee\AppData\Local\Microsoft\WindowsApps;C:\Program Files (x86)\GLFW\lib;C:\OpenCV\OpenCV-2.2.0\build_x64\bin;
1>Done executing task "SetEnv".
1>Task "SetEnv"
1>  LIB=C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\lib\amd64;C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\atlmfc\lib\amd64;C:\Program Files (x86)\Windows Kits\8.1\lib\winv6.3\um\x64;;
1>Done executing task "SetEnv".
1>Task "SetEnv"
1>  LIBPATH=C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\atlmfc\lib\amd64;C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\lib\amd64;
1>Done executing task "SetEnv".
1>Task "SetEnv"
1>  INCLUDE=C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\include;C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\atlmfc\include;C:\Program Files (x86)\Windows Kits\8.1\Include\um;C:\Program Files (x86)\Windows Kits\8.1\Include\shared;C:\Program Files (x86)\Windows Kits\8.1\Include\winrt;;
1>Done executing task "SetEnv".
1>Done building target "SetBuildDefaultEnvironmentVariables" in project "opencv_python.vcxproj".
1>Target "SetUserMacroEnvironmentVariables" skipped, due to false condition; ('@(BuildMacro)' != '') was evaluated as ('' != '').
1>Target "GetResolvedWinMD" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "PrepareForBuild" depends on it):
1>Done building target "GetResolvedWinMD" in project "opencv_python.vcxproj".
1>Target "PlatformPrepareForBuild" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.Cpp.Platform.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "PrepareForBuild" depends on it):
1>Task "VCMessage" skipped, due to false condition; ('$(_Error64bitToolsNotInstalled)' == 'true') was evaluated as ('' == 'true').
1>Task "VCMessage" skipped, due to false condition; ('$(ConfigurationPlatformExists)' != 'true') was evaluated as ('true' != 'true').
1>Task "VCMessage" skipped, due to false condition; ('$(ToolsetTargetsFound)' != 'true') was evaluated as ('true' != 'true').
1>Done building target "PlatformPrepareForBuild" in project "opencv_python.vcxproj".
1>Target "GetFrameworkPaths" skipped. Previously built successfully.
1>Target "GetReferenceAssemblyPaths" skipped. Previously built successfully.
1>Target "SetCABuildNativeEnvironmentVariables" in file "C:\Program Files (x86)\MSBuild\Microsoft\VisualStudio\v12.0\CodeAnalysis\Microsoft.CodeAnalysis.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "PrepareForBuild" depends on it):
1>Initializing task factory "CodeTaskFactory" from assembly "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Build.Tasks.v12.0.dll".
1>Using "SetEnvironmentVariable" task from the task factory "Code Task Factory".
1>Task "SetEnvironmentVariable"
1>Done executing task "SetEnvironmentVariable".
1>Done building target "SetCABuildNativeEnvironmentVariables" in project "opencv_python.vcxproj".
1>Target "PrepareForBuild" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "ResolveAssemblyReferences" depends on it):
1>Task "VCMessage" skipped, due to false condition; ('$(DesignTimeBuild)' != 'true' and '$(ConfigurationPlatformExists)' != 'true') was evaluated as ('' != 'true' and 'true' != 'true').
1>Using "MakeDir" task from assembly "Microsoft.Build.Tasks.v12.0, Version=12.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a".
1>Task "MakeDir"
1>Done executing task "MakeDir".
1>Task "VCMessage" skipped, due to false condition; ('$(DesignTimeBuild)'!='true' and '$(WindowsAppContainer)'=='true' and '$(ConfigurationType)'!='Application' and '$(ConfigurationType)'!='DynamicLibrary' and '$(ConfigurationType)'!='StaticLibrary') was evaluated as (''!='true' and 'false'=='true' and 'DynamicLibrary'!='Application' and 'DynamicLibrary'!='DynamicLibrary' and 'DynamicLibrary'!='StaticLibrary').
1>Task "VCMessage" skipped, due to false condition; ('$(DesignTimeBuild)'!='true' and '$(VCInstallDir)'=='' and '$(UseEnv)' != 'true' and ('$(TargetFrameworkVersion)'=='v3.5' or '$(TargetFrameworkVersion)'=='v3.0' or '$(TargetFrameworkVersion)'=='v2.0' )) was evaluated as (''!='true' and 'C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\'=='' and '' != 'true' and ('v4.0'=='v3.5' or 'v4.0'=='v3.0' or 'v4.0'=='v2.0' )).
1>Task "VCMessage" skipped, due to false condition; ('$(DesignTimeBuild)'!='true' and '$(VCInstallDir)'=='' and '$(UseEnv)' != 'true' and '$(PlatformToolset)'=='v90') was evaluated as (''!='true' and 'C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\'=='' and '' != 'true' and 'v120'=='v90').
1>Task "VCMessage" skipped, due to false condition; ('$(VCInstallDir)'=='' and '$(UseEnv)' != 'true') was evaluated as ('C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\'=='' and '' != 'true').
1>Task "VCMessage" skipped, due to false condition; ('$(WindowsSDKDir)'=='' and '$(UseEnv)' != 'true') was evaluated as ('C:\Program Files (x86)\Windows Kits\8.1\'=='' and '' != 'true').
1>Task "VCMessage" skipped, due to false condition; ('$(IntDirTrailingSlashWarning)'=='true') was evaluated as (''=='true').
1>Task "VCMessage" skipped, due to false condition; ('$(OutDirTrailingSlashWarning)'=='true') was evaluated as (''=='true').
1>Task "VCMessage" skipped, due to false condition; ('%(CompatibilityIssues.Identity)' != '' and '$(DesignTimeBuild)'!='true') was evaluated as ('' != '' and ''!='true').
1>Task "VCMessage" skipped, due to false condition; ('$(_MBCS_Using)' == 'true' and '$(_MBCS_Installed)' != 'true' and '$(DesignTimeBuild)' != 'true') was evaluated as ('' == 'true' and '' != 'true' and '' != 'true').
1>Task "VCMessage" skipped, due to false condition; ('$(IgnoreWarnIntDirSharingDetected)' != 'true' and '$(IntDirSharingDetected)' == 'true') was evaluated as ('' != 'true' and '' == 'true').
1>Task "VCMessage" skipped, due to false condition; ('$(IgnoreWarnIntDirInTempDetected)' != 'true' and ('$(_IntDirFullpath.StartsWith($(Tmp), true, null))' == 'true' or '$(_IntDirFullpath.StartsWith($(Temp), true, null))' == 'true' or '$(_OutDirFullpath.StartsWith($(Tmp), true, null))' == 'true' or '$(_OutDirFullpath.StartsWith($(Temp), true, null))' == 'true')) was evaluated as ('' != 'true' and ('False' == 'true' or 'False' == 'true' or 'False' == 'true' or 'False' == 'true')).
1>Task "MakeDir"
1>Done executing task "MakeDir".
1>Done building target "PrepareForBuild" in project "opencv_python.vcxproj".
1>Target "_PrepareForReferenceResolution" skipped. Previously built successfully.
1>Target "ComputeCrtSDKReference" skipped, due to false condition; ('@(ClCompile)'!='' and '$(WindowsAppContainer)'=='true' and '$(UseCrtSDKReference)' != 'false') was evaluated as ('C:\OpenCV\OpenCV-2.2.0\modules\python\cv.cpp'!='' and 'false'=='true' and '' != 'false').
1>Target "GetInstalledSDKLocations" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "ResolveSDKReferences" depends on it):
1>Task "GetInstalledSDKLocations" skipped, due to false condition; ('@(SDKReference)' != '') was evaluated as ('' != '').
1>Done building target "GetInstalledSDKLocations" in project "opencv_python.vcxproj".
1>Target "ResolveSDKReferences" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "ResolveAssemblyReferences" depends on it):
1>Task "ResolveSDKReference" skipped, due to false condition; ('@(SDKReference)'!='') was evaluated as (''!='').
1>Done building target "ResolveSDKReferences" in project "opencv_python.vcxproj".
1>Target "ResolveSDKReferences" skipped. Previously built successfully.
1>Target "ExpandSDKReferences" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "ResolveAssemblyReferences" depends on it):
1>Task "GetSDKReferenceFiles" skipped, due to false condition; ('@(ResolvedSDKReference)'!='') was evaluated as (''!='').
1>Done building target "ExpandSDKReferences" in project "opencv_python.vcxproj".
1>Target "ResolveAssemblyReferences" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "ResolveReferences" depends on it):
1>Task "ResolveAssemblyReference" skipped, due to false condition; ('@(Reference)'!='' or '@(_ResolvedProjectReferencePaths)'!='' or '@(_ExplicitReference)' != '') was evaluated as (''!='' or ''!='' or '' != '').
1>Done building target "ResolveAssemblyReferences" in project "opencv_python.vcxproj".
1>Target "GenerateBindingRedirects" skipped, due to false condition; ('$(AutoGenerateBindingRedirects)' == 'true' and '$(GenerateBindingRedirectsOutputType)' == 'true') was evaluated as ('' == 'true' and '' == 'true').
1>Target "ResolveComReferences" skipped, due to false condition; ('@(COMReference)'!='' or '@(COMFileReference)'!='') was evaluated as (''!='' or ''!='').
1>Target "AfterResolveReferences" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "ResolveReferences" depends on it):
1>Done building target "AfterResolveReferences" in project "opencv_python.vcxproj".
1>Target "ImplicitlyExpandDesignTimeFacades" skipped, due to false condition; ('$(ImplicitlyExpandDesignTimeFacades)' == 'true') was evaluated as ('' == 'true').
1>Target "ResolveTestReferences" skipped, due to false condition; ('@(Shadow)'!='') was evaluated as (''!='').
1>Target "ResolveReferences" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "Build" depends on it):
1>Done building target "ResolveReferences" in project "opencv_python.vcxproj".
1>Target "PrepareForBuild" skipped. Previously built successfully.
1>Target "PrepareForBuild" skipped. Previously built successfully.
1>Target "InitializeBuildStatus" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "Build" depends on it):
1>Using "ReadLinesFromFile" task from assembly "Microsoft.Build.Tasks.v12.0, Version=12.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a".
1>Task "ReadLinesFromFile"
1>Done executing task "ReadLinesFromFile".
1>Using "WriteLinesToFile" task from assembly "Microsoft.Build.Tasks.v12.0, Version=12.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a".
1>Task "WriteLinesToFile"
1>Done executing task "WriteLinesToFile".
1>Using "Touch" task from assembly "Microsoft.Build.Tasks.v12.0, Version=12.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a".
1>Task "Touch"
1>  Touching "opencv_python.dir\Debug\opencv_python.tlog\unsuccessfulbuild".
1>Done executing task "Touch".
1>Done building target "InitializeBuildStatus" in project "opencv_python.vcxproj".
1>Target "AssignProjectConfiguration" skipped. Previously built successfully.
1>Target "_SplitProjectReferencesByFileExistence" skipped. Previously built successfully.
1>Target "BuildGenerateSourcesTraverse" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "BuildGenerateSources" depends on it):
1>Task "MSBuild" skipped, due to false condition; ('$(BuildPassReferences)' == 'true' and '@(ProjectReferenceWithConfiguration)' != '' and '@(_MSBuildProjectReferenceExistent)' != '' and '%(_MSBuildProjectReferenceExistent.BuildReference)' == 'true') was evaluated as ('' == 'true' and 'C:/OpenCV/OpenCV-2.2.0/build_x64/ZERO_CHECK.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/calib3d/opencv_calib3d.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/contrib/opencv_contrib.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/core/opencv_core.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/features2d/opencv_features2d.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/flann/opencv_flann.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/highgui/opencv_highgui.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/imgproc/opencv_imgproc.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/3rdparty/lapack/opencv_lapack.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/legacy/opencv_legacy.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/ml/opencv_ml.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/objdetect/opencv_objdetect.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/video/opencv_video.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/3rdparty/zlib/zlib.vcxproj' != '' and 'C:/OpenCV/OpenCV-2.2.0/build_x64/ZERO_CHECK.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/calib3d/opencv_calib3d.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/contrib/opencv_contrib.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/core/opencv_core.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/features2d/opencv_features2d.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/flann/opencv_flann.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/highgui/opencv_highgui.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/imgproc/opencv_imgproc.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/3rdparty/lapack/opencv_lapack.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/legacy/opencv_legacy.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/ml/opencv_ml.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/objdetect/opencv_objdetect.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/video/opencv_video.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/3rdparty/zlib/zlib.vcxproj' != '' and 'true' == 'true').
1>Done building target "BuildGenerateSourcesTraverse" in project "opencv_python.vcxproj".
1>Target "PrepareForBuild" skipped. Previously built successfully.
1>Target "ResolveReferences" skipped. Previously built successfully.
1>Target "BeforeBuildGenerateSources" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.BuildSteps.Targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "_BuildGenerateSourcesAction" depends on it):
1>Done building target "BeforeBuildGenerateSources" in project "opencv_python.vcxproj".
1>Target "PreBuildEvent" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppCommon.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "_BuildGenerateSourcesAction" depends on it):
1>Task "Message" skipped, due to false condition; ('%(PreBuildEvent.Message)' != '' and '%(PreBuildEvent.Command)' != '') was evaluated as ('' != '' and '' != '').
1>Task "Exec" skipped, due to false condition; ('%(PreBuildEvent.Command)' != '') was evaluated as ('' != '').
1>Done building target "PreBuildEvent" in project "opencv_python.vcxproj".
1>Target "PrepareForBuild" skipped. Previously built successfully.
1>Target "SetBuildDefaultEnvironmentVariables" skipped. Previously built successfully.
1>Target "SetUserMacroEnvironmentVariables" skipped, due to false condition; ('@(BuildMacro)' != '') was evaluated as ('' != '').
1>Target "_SelectedFiles" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "SelectCustomBuild" depends on it):
1>Done building target "_SelectedFiles" in project "opencv_python.vcxproj".
1>Target "SelectCustomBuild" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "CustomBuild" depends on it):
1>Done building target "SelectCustomBuild" in project "opencv_python.vcxproj".
1>Target "ComputeCustomBuildOutput" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "CustomBuild" depends on it):
1>Task "CreateItem" skipped, due to false condition; ('%(CustomBuildDirsToMake.OutputFileToTool)'!='') was evaluated as (''!='').
1>Task "CreateItem" skipped, due to false condition; ('%(CustomBuildDirsToMake.OutputFileToTool)'!='') was evaluated as (''!='').
1>Task "CreateItem" skipped, due to false condition; ('%(CustomBuildDirsToMake.OutputFileToTool)'!='') was evaluated as (''!='').
1>Task "MakeDir"
1>Done executing task "MakeDir".
1>Done building target "ComputeCustomBuildOutput" in project "opencv_python.vcxproj".
1>Target "CustomBuild" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppCommon.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "_BuildGenerateSourcesAction" depends on it):
1>Using "CustomBuild" task from assembly "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.Build.CppTasks.Common.dll".
1>Task "CustomBuild"
1>  Write Tracking Logs:
1>  	opencv_python.dir\Debug\opencv_python.tlog\custombuild.write.1.tlog
1>  Read Tracking Logs:
1>  	opencv_python.dir\Debug\opencv_python.tlog\custombuild.read.1.tlog
1>  Outputs for C:\OPENCV\OPENCV-2.2.0\BUILD_X64\CMAKEFILES\60BA148851E49D9609E55714269B34D4\GENERATED0.I.RULE|C:\OPENCV\OPENCV-2.2.0\BUILD_X64\CMAKEFILES\60BA148851E49D9609E55714269B34D4\PYOPENCV_GENERATED_FUNCS.H.RULE|C:\OPENCV\OPENCV-2.2.0\MODULES\PYTHON\CMAKELISTS.TXT:
1>  	C:\OPENCV\OPENCV-2.2.0\BUILD_X64\MODULES\PYTHON\CMAKEFILES\GENERATE.STAMP
1>  	C:\OPENCV\OPENCV-2.2.0\BUILD_X64\MODULES\PYTHON\GENERATED0.I
1>  	C:\OPENCV\OPENCV-2.2.0\BUILD_X64\MODULES\PYTHON\PYOPENCV_GENERATED_FUNCS.H
1>  	C:\OPENCV\OPENCV-2.2.0\BUILD_X64\MODULES\PYTHON\PYOPENCV_GENERATED_FUNC_TAB.H
1>  	C:\OPENCV\OPENCV-2.2.0\BUILD_X64\MODULES\PYTHON\PYOPENCV_GENERATED_TYPES.H
1>  	C:\OPENCV\OPENCV-2.2.0\BUILD_X64\MODULES\PYTHON\PYOPENCV_GENERATED_TYPE_REG.H
1>  	C:\OPENCV\OPENCV-2.2.0\BUILD_X64\MODULES\PYTHON\PYOPENCV_GENERATED_CONST_REG.H
1>  All outputs are up-to-date.
1>Done executing task "CustomBuild".
1>Done building target "CustomBuild" in project "opencv_python.vcxproj".
1>Target "FxCompile" skipped, due to false condition; ('@(FxCompile)' != '') was evaluated as ('' != '').
1>Target "Xsd" skipped, due to false condition; ('@(Xsd)' != '') was evaluated as ('' != '').
1>Target "_Xsd" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "_BuildGenerateSourcesAction" depends on it):
1>Done building target "_Xsd" in project "opencv_python.vcxproj".
1>Target "MakeDirsForMidl" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "_Midl" depends on it):
1>Task "Makedir"
1>Done executing task "Makedir".
1>Done building target "MakeDirsForMidl" in project "opencv_python.vcxproj".
1>Target "Midl" skipped, due to false condition; ('@(Midl)' != '') was evaluated as ('' != '').
1>Target "FxCompile" skipped, due to false condition; ('@(FxCompile)' != '') was evaluated as ('' != '').
1>Target "ComputeMIDLGeneratedCompileInputs" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "_Midl" depends on it):
1>Done building target "ComputeMIDLGeneratedCompileInputs" in project "opencv_python.vcxproj".
1>Target "AfterMidl" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "_Midl" depends on it):
1>Done building target "AfterMidl" in project "opencv_python.vcxproj".
1>Target "_Midl" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "_BuildGenerateSourcesAction" depends on it):
1>Done building target "_Midl" in project "opencv_python.vcxproj".
1>Target "AfterBuildGenerateSources" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.BuildSteps.Targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "_BuildGenerateSourcesAction" depends on it):
1>Done building target "AfterBuildGenerateSources" in project "opencv_python.vcxproj".
1>Target "AfterBuildGenerateSourcesEvent" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "_BuildGenerateSourcesAction" depends on it):
1>Done building target "AfterBuildGenerateSourcesEvent" in project "opencv_python.vcxproj".
1>Target "_BuildGenerateSourcesAction" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "BuildGenerateSources" depends on it):
1>Done building target "_BuildGenerateSourcesAction" in project "opencv_python.vcxproj".
1>Target "BuildGenerateSources" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "Build" depends on it):
1>Done building target "BuildGenerateSources" in project "opencv_python.vcxproj".
1>Target "AssignProjectConfiguration" skipped. Previously built successfully.
1>Target "_SplitProjectReferencesByFileExistence" skipped. Previously built successfully.
1>Target "BuildCompileTraverse" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "BuildCompile" depends on it):
1>Task "MSBuild" skipped, due to false condition; ('$(BuildPassReferences)' == 'true' and '@(ProjectReferenceWithConfiguration)' != '' and '@(_MSBuildProjectReferenceExistent)' != ''  and '%(_MSBuildProjectReferenceExistent.BuildReference)' == 'true') was evaluated as ('' == 'true' and 'C:/OpenCV/OpenCV-2.2.0/build_x64/ZERO_CHECK.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/calib3d/opencv_calib3d.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/contrib/opencv_contrib.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/core/opencv_core.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/features2d/opencv_features2d.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/flann/opencv_flann.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/highgui/opencv_highgui.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/imgproc/opencv_imgproc.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/3rdparty/lapack/opencv_lapack.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/legacy/opencv_legacy.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/ml/opencv_ml.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/objdetect/opencv_objdetect.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/video/opencv_video.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/3rdparty/zlib/zlib.vcxproj' != '' and 'C:/OpenCV/OpenCV-2.2.0/build_x64/ZERO_CHECK.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/calib3d/opencv_calib3d.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/contrib/opencv_contrib.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/core/opencv_core.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/features2d/opencv_features2d.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/flann/opencv_flann.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/highgui/opencv_highgui.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/imgproc/opencv_imgproc.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/3rdparty/lapack/opencv_lapack.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/legacy/opencv_legacy.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/ml/opencv_ml.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/objdetect/opencv_objdetect.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/video/opencv_video.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/3rdparty/zlib/zlib.vcxproj' != ''  and 'true' == 'true').
1>Done building target "BuildCompileTraverse" in project "opencv_python.vcxproj".
1>Target "PrepareForBuild" skipped. Previously built successfully.
1>Target "ResolveReferences" skipped. Previously built successfully.
1>Target "BeforeClCompile" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "_ClCompile" depends on it):
1>Done building target "BeforeClCompile" in project "opencv_python.vcxproj".
1>Target "ComputeMIDLGeneratedCompileInputs" skipped. Previously built successfully.
1>Target "ComputeCLInputPDBName" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "_ClCompile" depends on it):
1>Done building target "ComputeCLInputPDBName" in project "opencv_python.vcxproj".
1>Target "ResolveReferences" skipped. Previously built successfully.
1>Target "ComputeReferenceCLInput" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "_ClCompile" depends on it):
1>Task "WriteLinesToFile" skipped, due to false condition; (('@(_ReferenceCopyLocalPaths)'!='') and '$(DesignTimeBuild)' != 'true') was evaluated as ((''!='') and '' != 'true').
1>Task "Message" skipped, due to false condition; ('$(_REFERENCE_DEBUG)'=='true') was evaluated as (''=='true').
1>Done building target "ComputeReferenceCLInput" in project "opencv_python.vcxproj".
1>Target "WarnCompileDuplicatedFilename" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "_ClCompile" depends on it):
1>Task "VCMessage" skipped, due to false condition; ('%(Filename)%(Extension)' != '@(ClCompile->'%(Filename)%(Extension)')' and '%(ObjectFileName)' == '@(ClCompile->Metadata(ObjectFileName)->Distinct())') was evaluated as ('cv.cpp' != 'cv.cpp' and 'opencv_python.dir\Debug\' == 'opencv_python.dir\Debug\').
1>Done building target "WarnCompileDuplicatedFilename" in project "opencv_python.vcxproj".
1>Target "MakeDirsForCl" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "_ClCompile" depends on it):
1>Task "MakeDir"
1>Done executing task "MakeDir".
1>Done building target "MakeDirsForCl" in project "opencv_python.vcxproj".
1>Target "_SelectedFiles" skipped. Previously built successfully.
1>Target "ComputeMIDLGeneratedCompileInputs" skipped. Previously built successfully.
1>Target "ComputeCLInputPDBName" skipped. Previously built successfully.
1>Target "ComputeReferenceCLInput" skipped. Previously built successfully.
1>Target "WarnCompileDuplicatedFilename" skipped. Previously built successfully.
1>Target "SelectCustomBuild" skipped. Previously built successfully.
1>Target "SelectClCompile" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "ClCompile" depends on it):
1>Done building target "SelectClCompile" in project "opencv_python.vcxproj".
1>Target "GenerateTargetFrameworkMonikerAttribute" skipped, due to false condition; ('$(GenerateTargetFrameworkAttribute)' == 'true') was evaluated as ('false' == 'true').
1>Target "ManagedIncrementalBuildPreProcessDependencyGraph" skipped, due to false condition; ('@(ClCompile)' != '' and '$(EnableManagedIncrementalBuild)' == 'True') was evaluated as ('C:\OpenCV\OpenCV-2.2.0\modules\python\cv.cpp' != '' and 'false' == 'True').
1>Target "ClCompile" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppCommon.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "_ClCompile" depends on it):
1>Task "Delete" skipped, due to false condition; ('%(ClCompile.DebugInformationFormat)' != '' and '%(ClCompile.DebugInformationFormat)' != 'OldStyle' and '%(ClCompile.ProgramDataBaseFileName)' != '' and !Exists(%(ClCompile.ProgramDataBaseFileName))) was evaluated as ('ProgramDatabase' != '' and 'ProgramDatabase' != 'OldStyle' and 'opencv_python.dir\Debug\vc120.pdb' != '' and !Exists(opencv_python.dir\Debug\vc120.pdb)).
1>Task "CL" skipped, due to false condition; ('%(ClCompile.PrecompiledHeader)' == 'Create' and '%(ClCompile.ExcludedFromBuild)'!='true' and '%(ClCompile.CompilerIteration)' == '') was evaluated as ('NotUsing' == 'Create' and ''!='true' and '' == '').
1>Using "CL" task from assembly "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.Build.CppTasks.Common.dll".
1>Task "CL"
1>  Read Tracking Logs:
1>  	opencv_python.dir\Debug\opencv_python.tlog\cl.read.1.tlog
1>  Outputs for C:\OPENCV\OPENCV-2.2.0\MODULES\PYTHON\CV.CPP:
1>  	C:\OPENCV\OPENCV-2.2.0\BUILD_X64\MODULES\PYTHON\OPENCV_PYTHON.DIR\DEBUG\CV.OBJ
1>  All outputs are up-to-date.
1>Done executing task "CL".
1>Done building target "ClCompile" in project "opencv_python.vcxproj".
1>Target "ManagedIncrementalBuildPostProcessDependencyGraph" skipped, due to false condition; ('@(ClCompile)' != '' and '$(EnableManagedIncrementalBuild)' == 'True') was evaluated as ('C:\OpenCV\OpenCV-2.2.0\modules\python\cv.cpp' != '' and 'false' == 'True').
1>Target "AfterClCompile" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "_ClCompile" depends on it):
1>Done building target "AfterClCompile" in project "opencv_python.vcxproj".
1>Target "_ClCompile" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "_BuildCompileAction" depends on it):
1>Done building target "_ClCompile" in project "opencv_python.vcxproj".
1>Target "_ResGen" skipped, due to false condition; ('@(EmbeddedResource)'!='') was evaluated as (''!='').
1>Target "BeforeResourceCompile" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "_ResourceCompile" depends on it):
1>Done building target "BeforeResourceCompile" in project "opencv_python.vcxproj".
1>Target "MakeDirsForResourceCompile" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "_ResourceCompile" depends on it):
1>Task "MakeDir"
1>Done executing task "MakeDir".
1>Done building target "MakeDirsForResourceCompile" in project "opencv_python.vcxproj".
1>Target "ResourceCompile" skipped, due to false condition; ('@(ResourceCompile)' != '') was evaluated as ('' != '').
1>Target "AfterResourceCompile" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "_ResourceCompile" depends on it):
1>Done building target "AfterResourceCompile" in project "opencv_python.vcxproj".
1>Target "_ResourceCompile" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "_BuildCompileAction" depends on it):
1>Done building target "_ResourceCompile" in project "opencv_python.vcxproj".
1>Target "_ImpLib" skipped, due to false condition; ('$(ImpLibCompiled)' == 'true') was evaluated as ('' == 'true').
1>Target "_Lib" skipped, due to false condition; ('$(LibCompiled)' == 'true') was evaluated as ('' == 'true').
1>Target "AfterBuildCompileEvent" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "_BuildCompileAction" depends on it):
1>Done building target "AfterBuildCompileEvent" in project "opencv_python.vcxproj".
1>Target "_BuildCompileAction" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "BuildCompile" depends on it):
1>Done building target "_BuildCompileAction" in project "opencv_python.vcxproj".
1>Target "BuildCompile" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "Build" depends on it):
1>Done building target "BuildCompile" in project "opencv_python.vcxproj".
1>Target "AssignProjectConfiguration" skipped. Previously built successfully.
1>Target "_SplitProjectReferencesByFileExistence" skipped. Previously built successfully.
1>Target "BuildLinkTraverse" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "BuildLink" depends on it):
1>Task "MSBuild" skipped, due to false condition; ('$(BuildPassReferences)' == 'true' and '@(ProjectReferenceWithConfiguration)' != '' and '@(_MSBuildProjectReferenceExistent)' != ''  and '%(_MSBuildProjectReferenceExistent.BuildReference)' == 'true') was evaluated as ('' == 'true' and 'C:/OpenCV/OpenCV-2.2.0/build_x64/ZERO_CHECK.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/calib3d/opencv_calib3d.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/contrib/opencv_contrib.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/core/opencv_core.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/features2d/opencv_features2d.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/flann/opencv_flann.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/highgui/opencv_highgui.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/imgproc/opencv_imgproc.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/3rdparty/lapack/opencv_lapack.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/legacy/opencv_legacy.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/ml/opencv_ml.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/objdetect/opencv_objdetect.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/video/opencv_video.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/3rdparty/zlib/zlib.vcxproj' != '' and 'C:/OpenCV/OpenCV-2.2.0/build_x64/ZERO_CHECK.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/calib3d/opencv_calib3d.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/contrib/opencv_contrib.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/core/opencv_core.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/features2d/opencv_features2d.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/flann/opencv_flann.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/highgui/opencv_highgui.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/imgproc/opencv_imgproc.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/3rdparty/lapack/opencv_lapack.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/legacy/opencv_legacy.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/ml/opencv_ml.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/objdetect/opencv_objdetect.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/modules/video/opencv_video.vcxproj;C:/OpenCV/OpenCV-2.2.0/build_x64/3rdparty/zlib/zlib.vcxproj' != ''  and 'true' == 'true').
1>Done building target "BuildLinkTraverse" in project "opencv_python.vcxproj".
1>Target "PrepareForBuild" skipped. Previously built successfully.
1>Target "ResolveReferences" skipped. Previously built successfully.
1>Target "ComputeLegacyManifestEmbedding" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "_BuildLinkAction" depends on it):
1>Task "VCMessage" skipped, due to false condition; ('$(RevertManifestEmbedding)' == 'true' and '$(_LegacyManifestEmbeddingDebug)' == 'true') was evaluated as ('' == 'true' and '' == 'true').
1>Done building target "ComputeLegacyManifestEmbedding" in project "opencv_python.vcxproj".
1>Target "BeforeLink" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "_Link" depends on it):
1>Done building target "BeforeLink" in project "opencv_python.vcxproj".
1>Target "ComputeRCOutputs" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "ComputeRCGeneratedLinkInputs" depends on it):
1>Done building target "ComputeRCOutputs" in project "opencv_python.vcxproj".
1>Target "ComputeRCGeneratedLinkInputs" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "_Link" depends on it):
1>Done building target "ComputeRCGeneratedLinkInputs" in project "opencv_python.vcxproj".
1>Target "ComputeManifestGeneratedLinkerInputs" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "_Link" depends on it):
1>Done building target "ComputeManifestGeneratedLinkerInputs" in project "opencv_python.vcxproj".
1>Target "ComputeCustomBuildOutput" skipped. Previously built successfully.
1>Target "ComputeMIDLGeneratedCompileInputs" skipped. Previously built successfully.
1>Target "ComputeCLInputPDBName" skipped. Previously built successfully.
1>Target "ComputeReferenceCLInput" skipped. Previously built successfully.
1>Target "WarnCompileDuplicatedFilename" skipped. Previously built successfully.
1>Target "ComputeCLOutputs" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "ComputeCLGeneratedLinkInputs" depends on it):
1>Done building target "ComputeCLOutputs" in project "opencv_python.vcxproj".
1>Target "ComputeCLGeneratedLinkInputs" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "_Link" depends on it):
1>Done building target "ComputeCLGeneratedLinkInputs" in project "opencv_python.vcxproj".
1>Target "ComputeLinkInputsFromProject" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "_Link" depends on it):
1>Done building target "ComputeLinkInputsFromProject" in project "opencv_python.vcxproj".
1>Target "PrepareForBuild" skipped. Previously built successfully.
1>Target "ResolveReferences" skipped. Previously built successfully.
1>Target "ResolvedLinkLib" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "ComputeReferenceLinkInputs" depends on it):
1>Task "MSBuild"
1>  Global Properties:
1>    Configuration=Debug
1>    Platform=x64
1>Building with tools version "12.0".
1>Target "_CheckForInvalidConfigurationAndPlatform" skipped. Previously built successfully.
1>Building with tools version "12.0".
1>Building with tools version "12.0".
1>Target "_CheckForInvalidConfigurationAndPlatform" skipped. Previously built successfully.
1>Target "GetResolvedLinkLibs" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\calib3d\opencv_calib3d.vcxproj" (entry point):
1>Done building target "GetResolvedLinkLibs" in project "opencv_calib3d.vcxproj".
1>Target "GetResolvedLinkLibs" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\features2d\opencv_features2d.vcxproj" (entry point):
1>Done building target "GetResolvedLinkLibs" in project "opencv_features2d.vcxproj".
1>Target "_CheckForInvalidConfigurationAndPlatform" skipped. Previously built successfully.
1>Building with tools version "12.0".
1>Target "_CheckForInvalidConfigurationAndPlatform" skipped. Previously built successfully.
1>Building with tools version "12.0".
1>Target "GetResolvedLinkLibs" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\flann\opencv_flann.vcxproj" (entry point):
1>Done building target "GetResolvedLinkLibs" in project "opencv_flann.vcxproj".
1>Target "_CheckForInvalidConfigurationAndPlatform" skipped. Previously built successfully.
1>Target "GetResolvedLinkLibs" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\legacy\opencv_legacy.vcxproj" (entry point):
1>Done building target "GetResolvedLinkLibs" in project "opencv_legacy.vcxproj".
1>Building with tools version "12.0".
1>Target "GetResolvedLinkLibs" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\core\opencv_core.vcxproj" (entry point):
1>Done building target "GetResolvedLinkLibs" in project "opencv_core.vcxproj".
1>Target "_CheckForInvalidConfigurationAndPlatform" skipped. Previously built successfully.
1>Building with tools version "12.0".
1>Target "SetBuildDefaultEnvironmentVariables" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.Cpp.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\zlib\zlib.vcxproj" (target "PrepareForBuild" depends on it):
1>Using "SetEnv" task from assembly "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.Build.CppTasks.Common.dll".
1>Task "SetEnv"
1>Building with tools version "12.0".
1>Target "_CheckForInvalidConfigurationAndPlatform" skipped. Previously built successfully.
1>Target "_CheckForInvalidConfigurationAndPlatform" skipped. Previously built successfully.
1>Target "GetResolvedLinkLibs" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\highgui\opencv_highgui.vcxproj" (entry point):
1>Done building target "GetResolvedLinkLibs" in project "opencv_highgui.vcxproj".
1>Target "GetResolvedLinkLibs" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\objdetect\opencv_objdetect.vcxproj" (entry point):
1>Done building target "GetResolvedLinkLibs" in project "opencv_objdetect.vcxproj".
1>SetBuildDefaultEnvironmentVariables:
1>  PATH=C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\bin\x86_amd64;C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\bin;C:\Program Files (x86)\Windows Kits\8.1\bin\x86;;C:\Program Files (x86)\Microsoft SDKs\Windows\v8.1A\bin\NETFX 4.5.1 Tools;C:\Program Files (x86)\Microsoft Visual Studio 12.0\Common7\Tools\bin;C:\Program Files (x86)\Microsoft Visual Studio 12.0\Common7\tools;C:\Program Files (x86)\Microsoft Visual Studio 12.0\Common7\ide;C:\Program Files (x86)\HTML Help Workshop;;C:\Program Files (x86)\MSBuild\12.0\bin\;C:\Windows\Microsoft.NET\Framework\v4.0.30319\;;C:\Program Files (x86)\Microsoft Visual Studio 12.0\Common7\IDE\CommonExtensions\Microsoft\TeamFoundation\Team Explorer\NativeBinaries/x86;C:\Program Files (x86)\NVIDIA Corporation\PhysX\Common;C:\Perl64\site\bin;C:\Perl64\bin;C:\texlive\2015\bin\win32;C:\Program Files\NOITOM\Axis Neuron\;C:\Windows\system32;C:\Windows;C:\Windows\System32\Wbem;C:\Windows\System32\WindowsPowerShell\v1.0\;C:\Program Files\Microsoft SQL Server\110\Tools\Binn\;C:\Program Files\MATLAB\R2015b\runtime\win64;C:\Program Files\MATLAB\R2015b\bin;C:\Program Files (x86)\EaseUS\Todo Backup\bin;C:\Users\jaejunlee\.dnx\bin;C:\Program Files\Microsoft DNX\Dnvm\;C:\Program Files\Microsoft SQL Server\120\Tools\Binn\;C:\Program Files (x86)\Skype\Phone\;C:\Program Files (x86)\CMake\bin;C:\OpenCV\opencv\build\x64\vc12\bin;C:\WINDOWS\system32;C:\WINDOWS;C:\WINDOWS\System32\Wbem;C:\WINDOWS\System32\WindowsPowerShell\v1.0\;C:\Program Files\Microsoft SQL Server\130\Tools\Binn\;C:\Program Files (x86)\Windows Kits\10\Windows Performance Toolkit\;C:\Program Files\Git\cmd;C:\Python27;C:\Program Files (x86)\Microsoft SQL Server\100\Tools\Binn\;C:\Program Files\Microsoft SQL Server\100\Tools\Binn\;C:\Program Files\Microsoft SQL Server\100\DTS\Binn\;C:\Users\jaejunlee\AppData\Local\Programs\Python\Python35-32\Scripts\;C:\Users\jaejunlee\AppData\Local\Programs\Python\Python35-32\;C:\Program Files\SumatraPDF;C:\Users\jaejunlee\AppData\Local\atom\bin;C:\Users\jaejunlee\AppData\Local\Programs\MiKTeX 2.9\miktex\bin\;C:\Qt\5.5\msvc2013_64\bin;C:\boost\boost_1_59_0\stage\x86\lib;C:\OpenCV\opencv\sources\build\install\x86\vc12\bin;C:\Users\jaejunlee\AppData\Local\Microsoft\WindowsApps;C:\Program Files (x86)\GLFW\lib;C:\OpenCV\OpenCV-2.2.0\build_x64\bin;
1>Done executing task "SetEnv".
1>Task "SetEnv"
1>  LIB=C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\lib\amd64;C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\atlmfc\lib\amd64;C:\Program Files (x86)\Windows Kits\8.1\lib\winv6.3\um\x64;;
1>Done executing task "SetEnv".
1>Task "SetEnv"
1>  LIBPATH=C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\atlmfc\lib\amd64;C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\lib\amd64;
1>Done executing task "SetEnv".
1>Task "SetEnv"
1>Building with tools version "12.0".
1>SetBuildDefaultEnvironmentVariables:
1>  INCLUDE=C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\include;C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\atlmfc\include;C:\Program Files (x86)\Windows Kits\8.1\Include\um;C:\Program Files (x86)\Windows Kits\8.1\Include\shared;C:\Program Files (x86)\Windows Kits\8.1\Include\winrt;;
1>Target "_CheckForInvalidConfigurationAndPlatform" skipped. Previously built successfully.
1>Done executing task "SetEnv".
1>Done building target "SetBuildDefaultEnvironmentVariables" in project "zlib.vcxproj".
1>Target "SetUserMacroEnvironmentVariables" skipped, due to false condition; ('@(BuildMacro)' != '') was evaluated as ('' != '').
1>Target "GetResolvedWinMD" skipped. Previously built successfully.
1>Target "PlatformPrepareForBuild" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.Cpp.Platform.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\zlib\zlib.vcxproj" (target "PrepareForBuild" depends on it):
1>Task "VCMessage" skipped, due to false condition; ('$(_Error64bitToolsNotInstalled)' == 'true') was evaluated as ('' == 'true').
1>Task "VCMessage" skipped, due to false condition; ('$(ConfigurationPlatformExists)' != 'true') was evaluated as ('true' != 'true').
1>Task "VCMessage" skipped, due to false condition; ('$(ToolsetTargetsFound)' != 'true') was evaluated as ('true' != 'true').
1>Done building target "PlatformPrepareForBuild" in project "zlib.vcxproj".
1>Target "GetResolvedLinkLibs" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\contrib\opencv_contrib.vcxproj" (entry point):
1>Done building target "GetResolvedLinkLibs" in project "opencv_contrib.vcxproj".
1>Target "GetFrameworkPaths" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.NetFramework.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\zlib\zlib.vcxproj" (target "PrepareForBuild" depends on it):
1>Done building target "GetFrameworkPaths" in project "zlib.vcxproj".
1>Target "GetWinFXPath" skipped, due to false condition; (('@(Page)' != '' or '@(ApplicationDefinition)' != '' or '@(Resource)' != '') and ('$(GetWinFXNativePath)' != '' or '$(GetWinFXWoWPath)' != '' )) was evaluated as (('' != '' or '' != '' or '' != '') and ('' != '' or '' != '' )).
1>Target "GetReferenceAssemblyPaths" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\zlib\zlib.vcxproj" (target "PrepareForBuild" depends on it):
1>Task "GetReferenceAssemblyPaths" skipped, due to false condition; ('$(TargetFrameworkMoniker)' != '' and ('$(_TargetFrameworkDirectories)' == '' or '$(_FullFrameworkReferenceAssemblyPaths)' == '')) was evaluated as ('' != '' and ('C:\Program Files (x86)\Reference Assemblies\Microsoft\Framework\.NETFramework\v4.0' == '' or 'C:\Program Files (x86)\Reference Assemblies\Microsoft\Framework\.NETFramework\v4.0' == '')).
1>Done building target "GetReferenceAssemblyPaths" in project "zlib.vcxproj".
1>Target "SetCABuildNativeEnvironmentVariables" in file "C:\Program Files (x86)\MSBuild\Microsoft\VisualStudio\v12.0\CodeAnalysis\Microsoft.CodeAnalysis.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\zlib\zlib.vcxproj" (target "PrepareForBuild" depends on it):
1>Initializing task factory "CodeTaskFactory" from assembly "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Build.Tasks.v12.0.dll".
1>Building with tools version "12.0".
1>Building with tools version "12.0".
1>Building with tools version "12.0".
1>Target "_CheckForInvalidConfigurationAndPlatform" skipped. Previously built successfully.
1>Target "_CheckForInvalidConfigurationAndPlatform" skipped. Previously built successfully.
1>Target "_CheckForInvalidConfigurationAndPlatform" skipped. Previously built successfully.
1>Target "GetResolvedLinkLibs" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\ZERO_CHECK.vcxproj" (entry point):
1>Done building target "GetResolvedLinkLibs" in project "ZERO_CHECK.vcxproj".
1>Target "GetResolvedLinkLibs" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\imgproc\opencv_imgproc.vcxproj" (entry point):
1>Done building target "GetResolvedLinkLibs" in project "opencv_imgproc.vcxproj".
1>Building with tools version "12.0".
1>Target "_CheckForInvalidConfigurationAndPlatform" skipped. Previously built successfully.
1>Target "GetResolvedLinkLibs" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\ml\opencv_ml.vcxproj" (entry point):
1>Done building target "GetResolvedLinkLibs" in project "opencv_ml.vcxproj".
1>Target "SetBuildDefaultEnvironmentVariables" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.Cpp.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\lapack\opencv_lapack.vcxproj" (target "PrepareForBuild" depends on it):
1>Using "SetEnv" task from assembly "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.Build.CppTasks.Common.dll".
1>Task "SetEnv"
1>  PATH=C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\bin\x86_amd64;C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\bin;C:\Program Files (x86)\Windows Kits\8.1\bin\x86;;C:\Program Files (x86)\Microsoft SDKs\Windows\v8.1A\bin\NETFX 4.5.1 Tools;C:\Program Files (x86)\Microsoft Visual Studio 12.0\Common7\Tools\bin;C:\Program Files (x86)\Microsoft Visual Studio 12.0\Common7\tools;C:\Program Files (x86)\Microsoft Visual Studio 12.0\Common7\ide;C:\Program Files (x86)\HTML Help Workshop;;C:\Program Files (x86)\MSBuild\12.0\bin\;C:\Windows\Microsoft.NET\Framework\v4.0.30319\;;C:\Program Files (x86)\Microsoft Visual Studio 12.0\Common7\IDE\CommonExtensions\Microsoft\TeamFoundation\Team Explorer\NativeBinaries/x86;C:\Program Files (x86)\NVIDIA Corporation\PhysX\Common;C:\Perl64\site\bin;C:\Perl64\bin;C:\texlive\2015\bin\win32;C:\Program Files\NOITOM\Axis Neuron\;C:\Windows\system32;C:\Windows;C:\Windows\System32\Wbem;C:\Windows\System32\WindowsPowerShell\v1.0\;C:\Program Files\Microsoft SQL Server\110\Tools\Binn\;C:\Program Files\MATLAB\R2015b\runtime\win64;C:\Program Files\MATLAB\R2015b\bin;C:\Program Files (x86)\EaseUS\Todo Backup\bin;C:\Users\jaejunlee\.dnx\bin;C:\Program Files\Microsoft DNX\Dnvm\;C:\Program Files\Microsoft SQL Server\120\Tools\Binn\;C:\Program Files (x86)\Skype\Phone\;C:\Program Files (x86)\CMake\bin;C:\OpenCV\opencv\build\x64\vc12\bin;C:\WINDOWS\system32;C:\WINDOWS;C:\WINDOWS\System32\Wbem;C:\WINDOWS\System32\WindowsPowerShell\v1.0\;C:\Program Files\Microsoft SQL Server\130\Tools\Binn\;C:\Program Files (x86)\Windows Kits\10\Windows Performance Toolkit\;C:\Program Files\Git\cmd;C:\Python27;C:\Program Files (x86)\Microsoft SQL Server\100\Tools\Binn\;C:\Program Files\Microsoft SQL Server\100\Tools\Binn\;C:\Program Files\Microsoft SQL Server\100\DTS\Binn\;C:\Users\jaejunlee\AppData\Local\Programs\Python\Python35-32\Scripts\;C:\Users\jaejunlee\AppData\Local\Programs\Python\Python35-32\;C:\Program Files\SumatraPDF;C:\Users\jaejunlee\AppData\Local\atom\bin;C:\Users\jaejunlee\AppData\Local\Programs\MiKTeX 2.9\miktex\bin\;C:\Qt\5.5\msvc2013_64\bin;C:\boost\boost_1_59_0\stage\x86\lib;C:\OpenCV\opencv\sources\build\install\x86\vc12\bin;C:\Users\jaejunlee\AppData\Local\Microsoft\WindowsApps;C:\Program Files (x86)\GLFW\lib;C:\OpenCV\OpenCV-2.2.0\build_x64\bin;
1>Done executing task "SetEnv".
1>Task "SetEnv"
1>  LIB=C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\lib\amd64;C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\atlmfc\lib\amd64;C:\Program Files (x86)\Windows Kits\8.1\lib\winv6.3\um\x64;;
1>Done executing task "SetEnv".
1>Task "SetEnv"
1>  LIBPATH=C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\atlmfc\lib\amd64;C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\lib\amd64;
1>SetCABuildNativeEnvironmentVariables:
1>Using "SetEnvironmentVariable" task from the task factory "Code Task Factory".
1>Done executing task "SetEnv".
1>Task "SetEnvironmentVariable"
1>Task "SetEnv"
1>  INCLUDE=C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\include;C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\atlmfc\include;C:\Program Files (x86)\Windows Kits\8.1\Include\um;C:\Program Files (x86)\Windows Kits\8.1\Include\shared;C:\Program Files (x86)\Windows Kits\8.1\Include\winrt;;
1>Done executing task "SetEnvironmentVariable".
1>Done building target "SetCABuildNativeEnvironmentVariables" in project "zlib.vcxproj".
1>Done executing task "SetEnv".
1>Done building target "SetBuildDefaultEnvironmentVariables" in project "opencv_lapack.vcxproj".
1>Target "PrepareForBuild" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\zlib\zlib.vcxproj" (target "GetResolvedLinkLibs" depends on it):
1>Task "VCMessage" skipped, due to false condition; ('$(DesignTimeBuild)' != 'true' and '$(ConfigurationPlatformExists)' != 'true') was evaluated as ('' != 'true' and 'true' != 'true').
1>Target "SetUserMacroEnvironmentVariables" skipped, due to false condition; ('@(BuildMacro)' != '') was evaluated as ('' != '').
1>Task "MakeDir"
1>Target "GetResolvedWinMD" skipped. Previously built successfully.
1>Done executing task "MakeDir".
1>Target "PlatformPrepareForBuild" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.Cpp.Platform.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\lapack\opencv_lapack.vcxproj" (target "PrepareForBuild" depends on it):
1>Task "VCMessage" skipped, due to false condition; ('$(_Error64bitToolsNotInstalled)' == 'true') was evaluated as ('' == 'true').
1>PrepareForBuild:
1>Task "VCMessage" skipped, due to false condition; ('$(DesignTimeBuild)'!='true' and '$(WindowsAppContainer)'=='true' and '$(ConfigurationType)'!='Application' and '$(ConfigurationType)'!='DynamicLibrary' and '$(ConfigurationType)'!='StaticLibrary') was evaluated as (''!='true' and 'false'=='true' and 'StaticLibrary'!='Application' and 'StaticLibrary'!='DynamicLibrary' and 'StaticLibrary'!='StaticLibrary').
1>Task "VCMessage" skipped, due to false condition; ('$(DesignTimeBuild)'!='true' and '$(VCInstallDir)'=='' and '$(UseEnv)' != 'true' and ('$(TargetFrameworkVersion)'=='v3.5' or '$(TargetFrameworkVersion)'=='v3.0' or '$(TargetFrameworkVersion)'=='v2.0' )) was evaluated as (''!='true' and 'C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\'=='' and '' != 'true' and ('v4.0'=='v3.5' or 'v4.0'=='v3.0' or 'v4.0'=='v2.0' )).
1>PlatformPrepareForBuild:
1>Task "VCMessage" skipped, due to false condition; ('$(ConfigurationPlatformExists)' != 'true') was evaluated as ('true' != 'true').
1>PrepareForBuild:
1>Task "VCMessage" skipped, due to false condition; ('$(DesignTimeBuild)'!='true' and '$(VCInstallDir)'=='' and '$(UseEnv)' != 'true' and '$(PlatformToolset)'=='v90') was evaluated as (''!='true' and 'C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\'=='' and '' != 'true' and 'v120'=='v90').
1>Task "VCMessage" skipped, due to false condition; ('$(VCInstallDir)'=='' and '$(UseEnv)' != 'true') was evaluated as ('C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\'=='' and '' != 'true').
1>Task "VCMessage" skipped, due to false condition; ('$(WindowsSDKDir)'=='' and '$(UseEnv)' != 'true') was evaluated as ('C:\Program Files (x86)\Windows Kits\8.1\'=='' and '' != 'true').
1>Task "VCMessage" skipped, due to false condition; ('$(IntDirTrailingSlashWarning)'=='true') was evaluated as (''=='true').
1>Task "VCMessage" skipped, due to false condition; ('$(OutDirTrailingSlashWarning)'=='true') was evaluated as (''=='true').
1>PlatformPrepareForBuild:
1>Task "VCMessage" skipped, due to false condition; ('$(ToolsetTargetsFound)' != 'true') was evaluated as ('true' != 'true').
1>PrepareForBuild:
1>Task "VCMessage" skipped, due to false condition; ('%(CompatibilityIssues.Identity)' != '' and '$(DesignTimeBuild)'!='true') was evaluated as ('' != '' and ''!='true').
1>Task "VCMessage" skipped, due to false condition; ('$(_MBCS_Using)' == 'true' and '$(_MBCS_Installed)' != 'true' and '$(DesignTimeBuild)' != 'true') was evaluated as ('' == 'true' and '' != 'true' and '' != 'true').
1>Done building target "PlatformPrepareForBuild" in project "opencv_lapack.vcxproj".
1>Target "GetFrameworkPaths" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.NetFramework.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\lapack\opencv_lapack.vcxproj" (target "PrepareForBuild" depends on it):
1>Done building target "GetFrameworkPaths" in project "opencv_lapack.vcxproj".
1>Target "GetWinFXPath" skipped, due to false condition; (('@(Page)' != '' or '@(ApplicationDefinition)' != '' or '@(Resource)' != '') and ('$(GetWinFXNativePath)' != '' or '$(GetWinFXWoWPath)' != '' )) was evaluated as (('' != '' or '' != '' or '' != '') and ('' != '' or '' != '' )).
1>Target "GetReferenceAssemblyPaths" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\lapack\opencv_lapack.vcxproj" (target "PrepareForBuild" depends on it):
1>Task "GetReferenceAssemblyPaths" skipped, due to false condition; ('$(TargetFrameworkMoniker)' != '' and ('$(_TargetFrameworkDirectories)' == '' or '$(_FullFrameworkReferenceAssemblyPaths)' == '')) was evaluated as ('' != '' and ('C:\Program Files (x86)\Reference Assemblies\Microsoft\Framework\.NETFramework\v4.0' == '' or 'C:\Program Files (x86)\Reference Assemblies\Microsoft\Framework\.NETFramework\v4.0' == '')).
1>Done building target "GetReferenceAssemblyPaths" in project "opencv_lapack.vcxproj".
1>PrepareForBuild:
1>Task "VCMessage" skipped, due to false condition; ('$(IgnoreWarnIntDirSharingDetected)' != 'true' and '$(IntDirSharingDetected)' == 'true') was evaluated as ('' != 'true' and '' == 'true').
1>Task "VCMessage" skipped, due to false condition; ('$(IgnoreWarnIntDirInTempDetected)' != 'true' and ('$(_IntDirFullpath.StartsWith($(Tmp), true, null))' == 'true' or '$(_IntDirFullpath.StartsWith($(Temp), true, null))' == 'true' or '$(_OutDirFullpath.StartsWith($(Tmp), true, null))' == 'true' or '$(_OutDirFullpath.StartsWith($(Temp), true, null))' == 'true')) was evaluated as ('' != 'true' and ('False' == 'true' or 'False' == 'true' or 'False' == 'true' or 'False' == 'true')).
1>Task "MakeDir"
1>Done executing task "MakeDir".
1>Done building target "PrepareForBuild" in project "zlib.vcxproj".
1>Target "_PrepareForReferenceResolution" skipped. Previously built successfully.
1>Target "SetCABuildNativeEnvironmentVariables" in file "C:\Program Files (x86)\MSBuild\Microsoft\VisualStudio\v12.0\CodeAnalysis\Microsoft.CodeAnalysis.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\lapack\opencv_lapack.vcxproj" (target "PrepareForBuild" depends on it):
1>Initializing task factory "CodeTaskFactory" from assembly "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Build.Tasks.v12.0.dll".
1>Target "ComputeCrtSDKReference" skipped, due to false condition; ('@(ClCompile)'!='' and '$(WindowsAppContainer)'=='true' and '$(UseCrtSDKReference)' != 'false') was evaluated as ('C:\OpenCV\OpenCV-2.2.0\3rdparty\zlib\adler32.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\zlib\compress.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\zlib\crc32.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\zlib\deflate.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\zlib\gzclose.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\zlib\gzlib.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\zlib\gzread.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\zlib\gzwrite.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\zlib\infback.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\zlib\inffast.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\zlib\inflate.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\zlib\inftrees.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\zlib\trees.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\zlib\uncompr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\zlib\zutil.c'!='' and 'false'=='true' and '' != 'false').
1>Target "BeforeResolveReferences" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\zlib\zlib.vcxproj" (target "ResolveReferences" depends on it):
1>Done building target "BeforeResolveReferences" in project "zlib.vcxproj".
1>Target "AssignProjectConfiguration" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\zlib\zlib.vcxproj" (target "ResolveReferences" depends on it):
1>Task "AssignProjectConfiguration"
1>  Project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/ZERO_CHECK.vcxproj" has been assigned the "Debug|x64" configuration.
1>Done executing task "AssignProjectConfiguration".
1>Done building target "AssignProjectConfiguration" in project "zlib.vcxproj".
1>Target "AssignProjectConfiguration" skipped. Previously built successfully.
1>Target "_SplitProjectReferencesByFileExistence" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\zlib\zlib.vcxproj" (target "ResolveProjectReferences" depends on it):
1>Task "ResolveNonMSBuildProjectOutput"
1>  Resolving project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/ZERO_CHECK.vcxproj".
1>  Project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/ZERO_CHECK.vcxproj" has not been resolved.
1>Done executing task "ResolveNonMSBuildProjectOutput".
1>Done building target "_SplitProjectReferencesByFileExistence" in project "zlib.vcxproj".
1>Target "_RemoveNameMetadataFromProjectReferenceItems" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\zlib\zlib.vcxproj" (target "ResolveProjectReferences" depends on it):
1>Done building target "_RemoveNameMetadataFromProjectReferenceItems" in project "zlib.vcxproj".
1>Target "ResolveProjectReferences" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\zlib\zlib.vcxproj" (target "ResolveReferences" depends on it):
1>Task "MSBuild"
1>  Global Properties:
1>    Configuration=Debug
1>    Platform=x64
1>Building with tools version "12.0".
1>Target "_CheckForInvalidConfigurationAndPlatform" skipped. Previously built successfully.
1>Target "GetTargetPath" skipped. Previously built successfully.
1>Done executing task "MSBuild".
1>Task "MSBuild" skipped, due to false condition; ('%(_MSBuildProjectReferenceExistent.BuildReference)' == 'true' and '@(ProjectReferenceWithConfiguration)' != '' and ('$(BuildingInsideVisualStudio)' == 'true' or '$(BuildProjectReferences)' != 'true') and '$(VisualStudioVersion)' == '10.0' and '@(_MSBuildProjectReferenceExistent)' != '') was evaluated as ('true' == 'true' and 'C:/OpenCV/OpenCV-2.2.0/build_x64/ZERO_CHECK.vcxproj' != '' and ('true' == 'true' or 'false' != 'true') and '12.0' == '10.0' and 'C:/OpenCV/OpenCV-2.2.0/build_x64/ZERO_CHECK.vcxproj' != '').
1>Task "MSBuild" skipped, due to false condition; ('%(_MSBuildProjectReferenceExistent.BuildReference)' == 'true' and '@(ProjectReferenceWithConfiguration)' != '' and '$(BuildingInsideVisualStudio)' != 'true' and '$(BuildProjectReferences)' == 'true' and '@(_MSBuildProjectReferenceExistent)' != '') was evaluated as ('true' == 'true' and 'C:/OpenCV/OpenCV-2.2.0/build_x64/ZERO_CHECK.vcxproj' != '' and 'true' != 'true' and 'false' == 'true' and 'C:/OpenCV/OpenCV-2.2.0/build_x64/ZERO_CHECK.vcxproj' != '').
1>Task "MSBuild"
1>  Global Properties:
1>    Configuration=Debug
1>    Platform=x64
1>Building with tools version "12.0".
1>Target "_CheckForInvalidConfigurationAndPlatform" skipped. Previously built successfully.
1>Target "GetNativeManifest" skipped. Previously built successfully.
1>Done executing task "MSBuild".
1>Task "Warning" skipped, due to false condition; ('@(ProjectReferenceWithConfiguration)' != '' and '@(_MSBuildProjectReferenceNonexistent)' != '') was evaluated as ('C:/OpenCV/OpenCV-2.2.0/build_x64/ZERO_CHECK.vcxproj' != '' and '' != '').
1>Done building target "ResolveProjectReferences" in project "zlib.vcxproj".
1>Target "FindInvalidProjectReferences" skipped, due to false condition; ('$(FindInvalidProjectReferences)' == 'true') was evaluated as ('' == 'true').
1>Target "ResolveNativeReferences" skipped, due to false condition; ('@(NativeReference)'!='') was evaluated as (''!='').
1>Target "_PrepareForReferenceResolution" skipped. Previously built successfully.
1>Target "GetFrameworkPaths" skipped. Previously built successfully.
1>Target "GetReferenceAssemblyPaths" skipped. Previously built successfully.
1>Target "PrepareForBuild" skipped. Previously built successfully.
1>Target "_PrepareForReferenceResolution" skipped. Previously built successfully.
1>Target "ComputeCrtSDKReference" skipped, due to false condition; ('@(ClCompile)'!='' and '$(WindowsAppContainer)'=='true' and '$(UseCrtSDKReference)' != 'false') was evaluated as ('C:\OpenCV\OpenCV-2.2.0\3rdparty\zlib\adler32.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\zlib\compress.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\zlib\crc32.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\zlib\deflate.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\zlib\gzclose.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\zlib\gzlib.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\zlib\gzread.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\zlib\gzwrite.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\zlib\infback.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\zlib\inffast.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\zlib\inflate.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\zlib\inftrees.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\zlib\trees.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\zlib\uncompr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\zlib\zutil.c'!='' and 'false'=='true' and '' != 'false').
1>Target "GetInstalledSDKLocations" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\zlib\zlib.vcxproj" (target "ResolveSDKReferences" depends on it):
1>Task "GetInstalledSDKLocations" skipped, due to false condition; ('@(SDKReference)' != '') was evaluated as ('' != '').
1>Done building target "GetInstalledSDKLocations" in project "zlib.vcxproj".
1>Target "ResolveSDKReferences" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\zlib\zlib.vcxproj" (target "ResolveAssemblyReferences" depends on it):
1>Task "ResolveSDKReference" skipped, due to false condition; ('@(SDKReference)'!='') was evaluated as (''!='').
1>Done building target "ResolveSDKReferences" in project "zlib.vcxproj".
1>Target "ResolveSDKReferences" skipped. Previously built successfully.
1>Target "ExpandSDKReferences" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\zlib\zlib.vcxproj" (target "ResolveAssemblyReferences" depends on it):
1>Task "GetSDKReferenceFiles" skipped, due to false condition; ('@(ResolvedSDKReference)'!='') was evaluated as (''!='').
1>Done building target "ExpandSDKReferences" in project "zlib.vcxproj".
1>Target "ResolveAssemblyReferences" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\zlib\zlib.vcxproj" (target "ResolveReferences" depends on it):
1>Task "ResolveAssemblyReference" skipped, due to false condition; ('@(Reference)'!='' or '@(_ResolvedProjectReferencePaths)'!='' or '@(_ExplicitReference)' != '') was evaluated as (''!='' or ''!='' or '' != '').
1>Done building target "ResolveAssemblyReferences" in project "zlib.vcxproj".
1>Target "GenerateBindingRedirects" skipped, due to false condition; ('$(AutoGenerateBindingRedirects)' == 'true' and '$(GenerateBindingRedirectsOutputType)' == 'true') was evaluated as ('' == 'true' and '' == 'true').
1>Target "ResolveComReferences" skipped, due to false condition; ('@(COMReference)'!='' or '@(COMFileReference)'!='') was evaluated as (''!='' or ''!='').
1>Target "AfterResolveReferences" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\zlib\zlib.vcxproj" (target "ResolveReferences" depends on it):
1>Done building target "AfterResolveReferences" in project "zlib.vcxproj".
1>Target "ImplicitlyExpandDesignTimeFacades" skipped, due to false condition; ('$(ImplicitlyExpandDesignTimeFacades)' == 'true') was evaluated as ('' == 'true').
1>Target "ResolveTestReferences" skipped, due to false condition; ('@(Shadow)'!='') was evaluated as (''!='').
1>Target "ResolveReferences" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\zlib\zlib.vcxproj" (target "GetResolvedLinkLibs" depends on it):
1>Done building target "ResolveReferences" in project "zlib.vcxproj".
1>Target "PrepareForBuild" skipped. Previously built successfully.
1>Target "ResolveReferences" skipped. Previously built successfully.
1>Target "ResolvedLinkLib" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\zlib\zlib.vcxproj" (target "GetResolvedLinkLibs" depends on it):
1>Task "MSBuild"
1>  Global Properties:
1>    Configuration=Debug
1>    Platform=x64
1>Building with tools version "12.0".
1>Target "_CheckForInvalidConfigurationAndPlatform" skipped. Previously built successfully.
1>Target "GetResolvedLinkLibs" skipped. Previously built successfully.
1>Done executing task "MSBuild".
1>Done building target "ResolvedLinkLib" in project "zlib.vcxproj".
1>Target "GetResolvedLinkLibs" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\zlib\zlib.vcxproj" (entry point):
1>Done building target "GetResolvedLinkLibs" in project "zlib.vcxproj".
1>Building with tools version "12.0".
1>Target "_CheckForInvalidConfigurationAndPlatform" skipped. Previously built successfully.
1>Target "GetResolvedLinkLibs" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\video\opencv_video.vcxproj" (entry point):
1>Done building target "GetResolvedLinkLibs" in project "opencv_video.vcxproj".
1>SetCABuildNativeEnvironmentVariables:
1>Using "SetEnvironmentVariable" task from the task factory "Code Task Factory".
1>Task "SetEnvironmentVariable"
1>Done executing task "SetEnvironmentVariable".
1>Done building target "SetCABuildNativeEnvironmentVariables" in project "opencv_lapack.vcxproj".
1>Target "PrepareForBuild" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\lapack\opencv_lapack.vcxproj" (target "GetResolvedLinkLibs" depends on it):
1>Task "VCMessage" skipped, due to false condition; ('$(DesignTimeBuild)' != 'true' and '$(ConfigurationPlatformExists)' != 'true') was evaluated as ('' != 'true' and 'true' != 'true').
1>Using "MakeDir" task from assembly "Microsoft.Build.Tasks.v12.0, Version=12.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a".
1>Task "MakeDir"
1>Done executing task "MakeDir".
1>Task "VCMessage" skipped, due to false condition; ('$(DesignTimeBuild)'!='true' and '$(WindowsAppContainer)'=='true' and '$(ConfigurationType)'!='Application' and '$(ConfigurationType)'!='DynamicLibrary' and '$(ConfigurationType)'!='StaticLibrary') was evaluated as (''!='true' and 'false'=='true' and 'StaticLibrary'!='Application' and 'StaticLibrary'!='DynamicLibrary' and 'StaticLibrary'!='StaticLibrary').
1>Task "VCMessage" skipped, due to false condition; ('$(DesignTimeBuild)'!='true' and '$(VCInstallDir)'=='' and '$(UseEnv)' != 'true' and ('$(TargetFrameworkVersion)'=='v3.5' or '$(TargetFrameworkVersion)'=='v3.0' or '$(TargetFrameworkVersion)'=='v2.0' )) was evaluated as (''!='true' and 'C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\'=='' and '' != 'true' and ('v4.0'=='v3.5' or 'v4.0'=='v3.0' or 'v4.0'=='v2.0' )).
1>Task "VCMessage" skipped, due to false condition; ('$(DesignTimeBuild)'!='true' and '$(VCInstallDir)'=='' and '$(UseEnv)' != 'true' and '$(PlatformToolset)'=='v90') was evaluated as (''!='true' and 'C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\'=='' and '' != 'true' and 'v120'=='v90').
1>Task "VCMessage" skipped, due to false condition; ('$(VCInstallDir)'=='' and '$(UseEnv)' != 'true') was evaluated as ('C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\'=='' and '' != 'true').
1>Task "VCMessage" skipped, due to false condition; ('$(WindowsSDKDir)'=='' and '$(UseEnv)' != 'true') was evaluated as ('C:\Program Files (x86)\Windows Kits\8.1\'=='' and '' != 'true').
1>Task "VCMessage" skipped, due to false condition; ('$(IntDirTrailingSlashWarning)'=='true') was evaluated as (''=='true').
1>Task "VCMessage" skipped, due to false condition; ('$(OutDirTrailingSlashWarning)'=='true') was evaluated as (''=='true').
1>Task "VCMessage" skipped, due to false condition; ('%(CompatibilityIssues.Identity)' != '' and '$(DesignTimeBuild)'!='true') was evaluated as ('' != '' and ''!='true').
1>Task "VCMessage" skipped, due to false condition; ('$(_MBCS_Using)' == 'true' and '$(_MBCS_Installed)' != 'true' and '$(DesignTimeBuild)' != 'true') was evaluated as ('' == 'true' and '' != 'true' and '' != 'true').
1>Task "VCMessage" skipped, due to false condition; ('$(IgnoreWarnIntDirSharingDetected)' != 'true' and '$(IntDirSharingDetected)' == 'true') was evaluated as ('' != 'true' and '' == 'true').
1>Task "VCMessage" skipped, due to false condition; ('$(IgnoreWarnIntDirInTempDetected)' != 'true' and ('$(_IntDirFullpath.StartsWith($(Tmp), true, null))' == 'true' or '$(_IntDirFullpath.StartsWith($(Temp), true, null))' == 'true' or '$(_OutDirFullpath.StartsWith($(Tmp), true, null))' == 'true' or '$(_OutDirFullpath.StartsWith($(Temp), true, null))' == 'true')) was evaluated as ('' != 'true' and ('False' == 'true' or 'False' == 'true' or 'False' == 'true' or 'False' == 'true')).
1>Task "MakeDir"
1>Done executing task "MakeDir".
1>Done building target "PrepareForBuild" in project "opencv_lapack.vcxproj".
1>Target "_PrepareForReferenceResolution" skipped. Previously built successfully.
1>Target "ComputeCrtSDKReference" skipped, due to false condition; ('@(ClCompile)'!='' and '$(WindowsAppContainer)'=='true' and '$(UseCrtSDKReference)' != 'false') was evaluated as ('C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dasum.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\daxpy.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dbdsdc.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dbdsqr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dcopy.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\ddot.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dgebd2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dgebrd.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dgelq2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dgelqf.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dgels.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dgelsd.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dgemm.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dgemv_custom.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dgeqr2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dgeqrf.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dger_custom.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dgesdd.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dgesv.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dgetf2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dgetrf.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dgetri.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dgetrs.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlabad.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlabrd.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlacpy.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlae2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlaebz.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlaed0.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlaed1.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlaed2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlaed3.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlaed4.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlaed5.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlaed6.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlaed7.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlaed8.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlaed9.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlaeda.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlaev2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlagtf.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlagts.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlaisnan.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlals0.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlalsa.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlalsd.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlamch_custom.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlamrg.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlaneg.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlange.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlanst.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlansy.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlapy2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlar1v.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlarf.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlarfb.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlarfg.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlarfp.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlarft.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlarnv.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlarra.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlarrb.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlarrc.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlarrd.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlarre.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlarrf.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlarrj.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlarrk.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlarrr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlarrv.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlartg_custom.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlaruv.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlas2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlascl.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlasd0.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlasd1.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlasd2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlasd3.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlasd4.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlasd5.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlasd6.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlasd7.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlasd8.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlasda.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlasdq.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlasdt.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlaset.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlasq1.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlasq2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlasq3.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlasq4.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlasq5.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlasq6.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlasrt.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlasr_custom.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlassq.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlasv2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlaswp.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlasyf.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlatrd.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlauu2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlauum.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dnrm2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dorg2r.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dorgbr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dorgl2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dorglq.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dorgqr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dorm2l.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dorm2r.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dormbr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dorml2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dormlq.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dormql.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dormqr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dormtr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dpotf2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dpotrf.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dpotri.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dpotrs.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\drot.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dscal.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dstebz.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dstein.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dstemr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dsteqr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dsterf.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dswap.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dsyevr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dsymv.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dsyr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dsyr2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dsyr2k.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dsyrk.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dsytd2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dsytf2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dsytrd.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dsytrf.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dsytri.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dsytrs.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dtrmm.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dtrmv.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dtrsm.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dtrti2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dtrtri.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dtrtrs.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\f77_aloc.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\idamax.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\ieeeck.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\iladlc.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\iladlr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\ilaenv_custom.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\ilaslc.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\ilaslr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\iparmq.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\isamax.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\pow_di.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\pow_ii.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\pow_ri.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\precomp.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sasum.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\saxpy.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sbdsdc.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sbdsqr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\scopy.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sdot.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sgebd2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sgebrd.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sgelq2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sgelqf.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sgels.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sgelsd.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sgemm.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sgemv_custom.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sgeqr2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sgeqrf.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sger_custom.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sgesdd.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sgesv.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sgetf2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sgetrf.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sgetri.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sgetrs.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slabad.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slabrd.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slacpy.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slae2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slaebz.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slaed0.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slaed1.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slaed2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slaed3.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slaed4.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slaed5.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slaed6.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slaed7.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slaed8.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slaed9.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slaeda.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slaev2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slagtf.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slagts.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slaisnan.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slals0.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slalsa.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slalsd.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slamch_custom.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slamrg.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slaneg.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slange.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slanst.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slansy.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slapy2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slar1v.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slarf.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slarfb.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slarfg.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slarfp.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slarft.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slarnv.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slarra.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slarrb.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slarrc.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slarrd.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slarre.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slarrf.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slarrj.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slarrk.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slarrr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slarrv.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slartg_custom.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slaruv.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slas2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slascl.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slasd0.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slasd1.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slasd2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slasd3.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slasd4.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slasd5.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slasd6.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slasd7.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slasd8.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slasda.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slasdq.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slasdt.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slaset.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slasq1.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slasq2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slasq3.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slasq4.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slasq5.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slasq6.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slasrt.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slasr_custom.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slassq.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slasv2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slaswp.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slatrd.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slauu2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slauum.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\snrm2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sorg2r.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sorgbr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sorgl2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sorglq.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sorgqr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sorm2l.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sorm2r.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sormbr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sorml2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sormlq.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sormql.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sormqr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sormtr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\spotf2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\spotrf.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\spotri.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\spotrs.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\srot.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sscal.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sstebz.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sstein.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sstemr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\ssteqr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\ssterf.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sswap.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\ssyevr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\ssymv.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\ssyr2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\ssyr2k.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\ssyrk.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\ssytd2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\ssytrd.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\strmm.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\strmv.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\strsm.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\strti2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\strtri.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\strtrs.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\s_cat.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\s_cmp.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\s_copy.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\xerbla.c'!='' and 'false'=='true' and '' != 'false').
1>Target "BeforeResolveReferences" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\lapack\opencv_lapack.vcxproj" (target "ResolveReferences" depends on it):
1>Done building target "BeforeResolveReferences" in project "opencv_lapack.vcxproj".
1>Target "AssignProjectConfiguration" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\lapack\opencv_lapack.vcxproj" (target "ResolveReferences" depends on it):
1>Using "AssignProjectConfiguration" task from assembly "Microsoft.Build.Tasks.v12.0, Version=12.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a".
1>Task "AssignProjectConfiguration"
1>  Project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/ZERO_CHECK.vcxproj" has been assigned the "Debug|x64" configuration.
1>Done executing task "AssignProjectConfiguration".
1>Done building target "AssignProjectConfiguration" in project "opencv_lapack.vcxproj".
1>Target "AssignProjectConfiguration" skipped. Previously built successfully.
1>Target "_SplitProjectReferencesByFileExistence" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\lapack\opencv_lapack.vcxproj" (target "ResolveProjectReferences" depends on it):
1>Using "ResolveNonMSBuildProjectOutput" task from assembly "Microsoft.Build.Tasks.v12.0, Version=12.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a".
1>Task "ResolveNonMSBuildProjectOutput"
1>  Resolving project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/ZERO_CHECK.vcxproj".
1>  Project reference "C:/OpenCV/OpenCV-2.2.0/build_x64/ZERO_CHECK.vcxproj" has not been resolved.
1>Done executing task "ResolveNonMSBuildProjectOutput".
1>Done building target "_SplitProjectReferencesByFileExistence" in project "opencv_lapack.vcxproj".
1>Target "_RemoveNameMetadataFromProjectReferenceItems" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\lapack\opencv_lapack.vcxproj" (target "ResolveProjectReferences" depends on it):
1>Done building target "_RemoveNameMetadataFromProjectReferenceItems" in project "opencv_lapack.vcxproj".
1>Target "ResolveProjectReferences" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\lapack\opencv_lapack.vcxproj" (target "ResolveReferences" depends on it):
1>Using "MSBuild" task from assembly "Microsoft.Build.Tasks.v12.0, Version=12.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a".
1>Task "MSBuild"
1>  Global Properties:
1>    Configuration=Debug
1>    Platform=x64
1>Building with tools version "12.0".
1>Target "_CheckForInvalidConfigurationAndPlatform" skipped. Previously built successfully.
1>Target "GetTargetPath" skipped. Previously built successfully.
1>Done executing task "MSBuild".
1>Task "MSBuild" skipped, due to false condition; ('%(_MSBuildProjectReferenceExistent.BuildReference)' == 'true' and '@(ProjectReferenceWithConfiguration)' != '' and ('$(BuildingInsideVisualStudio)' == 'true' or '$(BuildProjectReferences)' != 'true') and '$(VisualStudioVersion)' == '10.0' and '@(_MSBuildProjectReferenceExistent)' != '') was evaluated as ('true' == 'true' and 'C:/OpenCV/OpenCV-2.2.0/build_x64/ZERO_CHECK.vcxproj' != '' and ('true' == 'true' or 'false' != 'true') and '12.0' == '10.0' and 'C:/OpenCV/OpenCV-2.2.0/build_x64/ZERO_CHECK.vcxproj' != '').
1>Task "MSBuild" skipped, due to false condition; ('%(_MSBuildProjectReferenceExistent.BuildReference)' == 'true' and '@(ProjectReferenceWithConfiguration)' != '' and '$(BuildingInsideVisualStudio)' != 'true' and '$(BuildProjectReferences)' == 'true' and '@(_MSBuildProjectReferenceExistent)' != '') was evaluated as ('true' == 'true' and 'C:/OpenCV/OpenCV-2.2.0/build_x64/ZERO_CHECK.vcxproj' != '' and 'true' != 'true' and 'false' == 'true' and 'C:/OpenCV/OpenCV-2.2.0/build_x64/ZERO_CHECK.vcxproj' != '').
1>Task "MSBuild"
1>  Global Properties:
1>    Configuration=Debug
1>    Platform=x64
1>Building with tools version "12.0".
1>Target "_CheckForInvalidConfigurationAndPlatform" skipped. Previously built successfully.
1>Target "GetNativeManifest" skipped. Previously built successfully.
1>Done executing task "MSBuild".
1>Task "Warning" skipped, due to false condition; ('@(ProjectReferenceWithConfiguration)' != '' and '@(_MSBuildProjectReferenceNonexistent)' != '') was evaluated as ('C:/OpenCV/OpenCV-2.2.0/build_x64/ZERO_CHECK.vcxproj' != '' and '' != '').
1>Done building target "ResolveProjectReferences" in project "opencv_lapack.vcxproj".
1>Target "FindInvalidProjectReferences" skipped, due to false condition; ('$(FindInvalidProjectReferences)' == 'true') was evaluated as ('' == 'true').
1>Target "ResolveNativeReferences" skipped, due to false condition; ('@(NativeReference)'!='') was evaluated as (''!='').
1>Target "_PrepareForReferenceResolution" skipped. Previously built successfully.
1>Target "GetFrameworkPaths" skipped. Previously built successfully.
1>Target "GetReferenceAssemblyPaths" skipped. Previously built successfully.
1>Target "PrepareForBuild" skipped. Previously built successfully.
1>Target "_PrepareForReferenceResolution" skipped. Previously built successfully.
1>Target "ComputeCrtSDKReference" skipped, due to false condition; ('@(ClCompile)'!='' and '$(WindowsAppContainer)'=='true' and '$(UseCrtSDKReference)' != 'false') was evaluated as ('C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dasum.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\daxpy.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dbdsdc.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dbdsqr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dcopy.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\ddot.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dgebd2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dgebrd.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dgelq2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dgelqf.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dgels.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dgelsd.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dgemm.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dgemv_custom.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dgeqr2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dgeqrf.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dger_custom.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dgesdd.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dgesv.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dgetf2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dgetrf.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dgetri.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dgetrs.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlabad.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlabrd.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlacpy.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlae2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlaebz.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlaed0.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlaed1.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlaed2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlaed3.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlaed4.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlaed5.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlaed6.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlaed7.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlaed8.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlaed9.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlaeda.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlaev2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlagtf.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlagts.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlaisnan.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlals0.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlalsa.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlalsd.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlamch_custom.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlamrg.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlaneg.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlange.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlanst.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlansy.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlapy2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlar1v.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlarf.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlarfb.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlarfg.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlarfp.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlarft.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlarnv.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlarra.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlarrb.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlarrc.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlarrd.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlarre.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlarrf.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlarrj.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlarrk.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlarrr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlarrv.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlartg_custom.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlaruv.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlas2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlascl.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlasd0.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlasd1.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlasd2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlasd3.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlasd4.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlasd5.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlasd6.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlasd7.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlasd8.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlasda.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlasdq.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlasdt.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlaset.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlasq1.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlasq2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlasq3.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlasq4.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlasq5.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlasq6.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlasrt.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlasr_custom.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlassq.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlasv2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlaswp.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlasyf.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlatrd.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlauu2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dlauum.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dnrm2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dorg2r.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dorgbr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dorgl2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dorglq.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dorgqr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dorm2l.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dorm2r.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dormbr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dorml2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dormlq.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dormql.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dormqr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dormtr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dpotf2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dpotrf.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dpotri.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dpotrs.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\drot.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dscal.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dstebz.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dstein.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dstemr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dsteqr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dsterf.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dswap.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dsyevr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dsymv.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dsyr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dsyr2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dsyr2k.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dsyrk.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dsytd2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dsytf2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dsytrd.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dsytrf.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dsytri.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dsytrs.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dtrmm.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dtrmv.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dtrsm.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dtrti2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dtrtri.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\dtrtrs.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\f77_aloc.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\idamax.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\ieeeck.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\iladlc.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\iladlr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\ilaenv_custom.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\ilaslc.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\ilaslr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\iparmq.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\isamax.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\pow_di.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\pow_ii.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\pow_ri.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\precomp.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sasum.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\saxpy.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sbdsdc.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sbdsqr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\scopy.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sdot.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sgebd2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sgebrd.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sgelq2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sgelqf.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sgels.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sgelsd.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sgemm.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sgemv_custom.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sgeqr2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sgeqrf.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sger_custom.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sgesdd.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sgesv.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sgetf2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sgetrf.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sgetri.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sgetrs.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slabad.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slabrd.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slacpy.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slae2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slaebz.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slaed0.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slaed1.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slaed2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slaed3.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slaed4.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slaed5.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slaed6.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slaed7.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slaed8.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slaed9.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slaeda.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slaev2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slagtf.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slagts.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slaisnan.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slals0.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slalsa.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slalsd.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slamch_custom.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slamrg.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slaneg.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slange.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slanst.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slansy.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slapy2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slar1v.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slarf.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slarfb.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slarfg.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slarfp.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slarft.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slarnv.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slarra.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slarrb.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slarrc.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slarrd.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slarre.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slarrf.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slarrj.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slarrk.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slarrr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slarrv.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slartg_custom.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slaruv.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slas2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slascl.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slasd0.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slasd1.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slasd2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slasd3.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slasd4.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slasd5.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slasd6.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slasd7.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slasd8.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slasda.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slasdq.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slasdt.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slaset.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slasq1.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slasq2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slasq3.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slasq4.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slasq5.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slasq6.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slasrt.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slasr_custom.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slassq.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slasv2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slaswp.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slatrd.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slauu2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\slauum.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\snrm2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sorg2r.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sorgbr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sorgl2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sorglq.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sorgqr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sorm2l.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sorm2r.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sormbr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sorml2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sormlq.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sormql.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sormqr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sormtr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\spotf2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\spotrf.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\spotri.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\spotrs.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\srot.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sscal.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sstebz.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sstein.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sstemr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\ssteqr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\ssterf.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\sswap.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\ssyevr.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\ssymv.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\ssyr2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\ssyr2k.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\ssyrk.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\ssytd2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\ssytrd.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\strmm.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\strmv.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\strsm.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\strti2.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\strtri.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\strtrs.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\s_cat.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\s_cmp.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\s_copy.c;C:\OpenCV\OpenCV-2.2.0\3rdparty\lapack\xerbla.c'!='' and 'false'=='true' and '' != 'false').
1>Target "GetInstalledSDKLocations" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\lapack\opencv_lapack.vcxproj" (target "ResolveSDKReferences" depends on it):
1>Task "GetInstalledSDKLocations" skipped, due to false condition; ('@(SDKReference)' != '') was evaluated as ('' != '').
1>Done building target "GetInstalledSDKLocations" in project "opencv_lapack.vcxproj".
1>Target "ResolveSDKReferences" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\lapack\opencv_lapack.vcxproj" (target "ResolveAssemblyReferences" depends on it):
1>Task "ResolveSDKReference" skipped, due to false condition; ('@(SDKReference)'!='') was evaluated as (''!='').
1>Done building target "ResolveSDKReferences" in project "opencv_lapack.vcxproj".
1>Target "ResolveSDKReferences" skipped. Previously built successfully.
1>Target "ExpandSDKReferences" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\lapack\opencv_lapack.vcxproj" (target "ResolveAssemblyReferences" depends on it):
1>Task "GetSDKReferenceFiles" skipped, due to false condition; ('@(ResolvedSDKReference)'!='') was evaluated as (''!='').
1>Done building target "ExpandSDKReferences" in project "opencv_lapack.vcxproj".
1>Target "ResolveAssemblyReferences" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\lapack\opencv_lapack.vcxproj" (target "ResolveReferences" depends on it):
1>Task "ResolveAssemblyReference" skipped, due to false condition; ('@(Reference)'!='' or '@(_ResolvedProjectReferencePaths)'!='' or '@(_ExplicitReference)' != '') was evaluated as (''!='' or ''!='' or '' != '').
1>Done building target "ResolveAssemblyReferences" in project "opencv_lapack.vcxproj".
1>Target "GenerateBindingRedirects" skipped, due to false condition; ('$(AutoGenerateBindingRedirects)' == 'true' and '$(GenerateBindingRedirectsOutputType)' == 'true') was evaluated as ('' == 'true' and '' == 'true').
1>Target "ResolveComReferences" skipped, due to false condition; ('@(COMReference)'!='' or '@(COMFileReference)'!='') was evaluated as (''!='' or ''!='').
1>Target "AfterResolveReferences" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\lapack\opencv_lapack.vcxproj" (target "ResolveReferences" depends on it):
1>Done building target "AfterResolveReferences" in project "opencv_lapack.vcxproj".
1>Target "ImplicitlyExpandDesignTimeFacades" skipped, due to false condition; ('$(ImplicitlyExpandDesignTimeFacades)' == 'true') was evaluated as ('' == 'true').
1>Target "ResolveTestReferences" skipped, due to false condition; ('@(Shadow)'!='') was evaluated as (''!='').
1>Target "ResolveReferences" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\lapack\opencv_lapack.vcxproj" (target "GetResolvedLinkLibs" depends on it):
1>Done building target "ResolveReferences" in project "opencv_lapack.vcxproj".
1>Target "PrepareForBuild" skipped. Previously built successfully.
1>Target "ResolveReferences" skipped. Previously built successfully.
1>Target "ResolvedLinkLib" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\lapack\opencv_lapack.vcxproj" (target "GetResolvedLinkLibs" depends on it):
1>Task "MSBuild"
1>  Global Properties:
1>    Configuration=Debug
1>    Platform=x64
1>Building with tools version "12.0".
1>Target "_CheckForInvalidConfigurationAndPlatform" skipped. Previously built successfully.
1>Target "GetResolvedLinkLibs" skipped. Previously built successfully.
1>Done executing task "MSBuild".
1>Done building target "ResolvedLinkLib" in project "opencv_lapack.vcxproj".
1>Target "GetResolvedLinkLibs" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\3rdparty\lapack\opencv_lapack.vcxproj" (entry point):
1>Done building target "GetResolvedLinkLibs" in project "opencv_lapack.vcxproj".
1>Done executing task "MSBuild".
1>Done building target "ResolvedLinkLib" in project "opencv_python.vcxproj".
1>Target "ComputeResolveLinkObj" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "ComputeReferenceLinkInputs" depends on it):
1>Task "CallTarget" skipped, due to false condition; ('%(_MSBuildProjectReferenceExistent.UseLibraryDependencyInputs)'=='true') was evaluated as ('false'=='true').
1>Done building target "ComputeResolveLinkObj" in project "opencv_python.vcxproj".
1>Target "ComputeReferenceLinkInputs" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "_Link" depends on it):
1>Task "VCMessage" skipped, due to false condition; ('%(ProjectReferenceToLink.ProjectType)' == 'DynamicLibrary' and '$(WindowsAppContainer)' == 'true' and '%(ProjectReferenceToLink.WindowsAppContainer)' != 'true') was evaluated as ('' == 'DynamicLibrary' and 'false' == 'true' and '' != 'true').
1>Task "Message" skipped, due to false condition; ('$(_REFERENCE_DEBUG)'=='true') was evaluated as (''=='true').
1>Done building target "ComputeReferenceLinkInputs" in project "opencv_python.vcxproj".
1>Target "ComputeManifestInputsTargets" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "_Link" depends on it):
1>Done building target "ComputeManifestInputsTargets" in project "opencv_python.vcxproj".
1>Target "ManifestResourceCompile" skipped, due to false condition; ('$(EmbedManifestBy)' == 'LINK' and '@(Manifest)' != '') was evaluated as ('LINK' == 'LINK' and '' != '').
1>Target "AssignWinFXEmbeddedResource" skipped, due to false condition; ('@(WinFXEmbeddedResource)' != '') was evaluated as ('' != '').
1>Target "AssignTargetPaths" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "PrepareResourceNames" depends on it):
1>Using "AssignTargetPath" task from assembly "Microsoft.Build.Tasks.v12.0, Version=12.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a".
1>Task "AssignTargetPath"
1>Done executing task "AssignTargetPath".
1>Task "AssignTargetPath"
1>Done executing task "AssignTargetPath".
1>Task "AssignTargetPath"
1>Done executing task "AssignTargetPath".
1>Task "AssignTargetPath"
1>Done executing task "AssignTargetPath".
1>Task "AssignTargetPath" skipped, due to false condition; ('@(_DeploymentBaseManifestWithTargetPath)'=='' and '%(None.Extension)'=='.manifest') was evaluated as (''=='' and '.i'=='.manifest').
1>Done building target "AssignTargetPaths" in project "opencv_python.vcxproj".
1>Target "AssignTargetPaths" skipped. Previously built successfully.
1>Target "SplitResourcesByCulture" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "PrepareResourceNames" depends on it):
1>Task "Warning" skipped, due to false condition; ('@(ResxWithNoCulture)'!='') was evaluated as (''!='').
1>Task "Warning" skipped, due to false condition; ('@(ResxWithCulture)'!='') was evaluated as (''!='').
1>Task "Warning" skipped, due to false condition; ('@(NonResxWithCulture)'!='') was evaluated as (''!='').
1>Task "Warning" skipped, due to false condition; ('@(NonResxWithNoCulture)'!='') was evaluated as (''!='').
1>Using "AssignCulture" task from assembly "Microsoft.Build.Tasks.v12.0, Version=12.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a".
1>Task "AssignCulture"
1>Done executing task "AssignCulture".
1>Done building target "SplitResourcesByCulture" in project "opencv_python.vcxproj".
1>Target "CreateManifestResourceNames" skipped, due to false condition; ('@(EmbeddedResource)' != '') was evaluated as ('' != '').
1>Target "CreateCustomManifestResourceNames" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "PrepareResourceNames" depends on it):
1>Done building target "CreateCustomManifestResourceNames" in project "opencv_python.vcxproj".
1>Target "PrepareResourceNames" in file "C:\Program Files (x86)\MSBuild\12.0\bin\Microsoft.Common.CurrentVersion.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "_Link" depends on it):
1>Done building target "PrepareResourceNames" in project "opencv_python.vcxproj".
1>Target "MakeDirsForLink" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "_Link" depends on it):
1>Task "MakeDir"
1>Done executing task "MakeDir".
1>Done building target "MakeDirsForLink" in project "opencv_python.vcxproj".
1>Target "DoLinkOutputFilesMatch" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppBuild.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "_Link" depends on it):
1>Task "VCMessage" skipped, due to false condition; ('@(_OutputFileFromLink)' == '') was evaluated as ('C:\OpenCV\OpenCV-2.2.0\build_x64\lib\Debug\cv.pyd' == '').
1>Task "VCMessage" skipped, due to false condition; ('@(_OutputFileFromLink)' != '' and '%(_OutputFileFromLink.FullPath)' != '$([System.IO.Path]::GetFullPath($(TargetPath)))') was evaluated as ('C:\OpenCV\OpenCV-2.2.0\build_x64\lib\Debug\cv.pyd' != '' and 'C:\OpenCV\OpenCV-2.2.0\build_x64\lib\Debug\cv.pyd' != 'C:\OpenCV\OpenCV-2.2.0\build_x64\lib\Debug\cv.pyd').
1>Task "VCMessage" skipped, due to false condition; ('@(_OutputFileFromLink)' != '' and '%(_OutputFileFromLink.Extension)' != '' and '%(_OutputFileFromLink.Extension)' != '$(TargetExt)') was evaluated as ('C:\OpenCV\OpenCV-2.2.0\build_x64\lib\Debug\cv.pyd' != '' and '.pyd' != '' and '.pyd' != '.pyd').
1>Task "VCMessage" skipped, due to false condition; ('@(_OutputFileFromLink)' != '' and '%(_OutputFileFromLink.Filename)' != '' and '%(_OutputFileFromLink.Filename)' != '$(TargetName)') was evaluated as ('C:\OpenCV\OpenCV-2.2.0\build_x64\lib\Debug\cv.pyd' != '' and 'cv' != '' and 'cv' != 'cv').
1>Task "VCMessage" skipped, due to false condition; ('%(Link.MinimumRequiredVersion)' != '' and ('%(Link.Subsystem)' == '' or '%(Link.Subsystem)' == 'NotSet')) was evaluated as ('' != '' and ('Console' == '' or 'Console' == 'NotSet')).
1>Done building target "DoLinkOutputFilesMatch" in project "opencv_python.vcxproj".
1>Target "PreLinkEvent" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppCommon.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "_Link" depends on it):
1>Task "Message" skipped, due to false condition; ('%(PreLinkEvent.Message)' != '' and '%(PreLinkEvent.Command)' != '') was evaluated as ('' != '' and '' != '').
1>Task "Exec" skipped, due to false condition; ('%(PreLinkEvent.Command)' != '') was evaluated as ('' != '').
1>Done building target "PreLinkEvent" in project "opencv_python.vcxproj".
1>Target "ComputeLinkSwitches" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppCommon.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "Link" depends on it):
1>Done building target "ComputeLinkSwitches" in project "opencv_python.vcxproj".
1>Target "Link" in file "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.CppCommon.targets" from project "C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.vcxproj" (target "_Link" depends on it):
1>Using "Link" task from assembly "C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.Build.CppTasks.Common.dll".
1>Task "Link"
1>  Write Tracking Logs:
1>  	opencv_python.dir\Debug\opencv_python.tlog\link.write.1.tlog
1>  	opencv_python.dir\Debug\opencv_python.tlog\link-cvtres.write.1.tlog
1>  	opencv_python.dir\Debug\opencv_python.tlog\link-cvtres.write.1.tlog
1>  	opencv_python.dir\Debug\opencv_python.tlog\link-rc.write.1.tlog
1>  Read Tracking Logs:
1>  	opencv_python.dir\Debug\opencv_python.tlog\link.read.1.tlog
1>  	opencv_python.dir\Debug\opencv_python.tlog\link-cvtres.read.1.tlog
1>  	opencv_python.dir\Debug\opencv_python.tlog\link-cvtres.read.1.tlog
1>  	opencv_python.dir\Debug\opencv_python.tlog\link-rc.read.1.tlog
1>  No output for C:\OPENCV\OPENCV-2.2.0\BUILD_X64\MODULES\PYTHON\OPENCV_PYTHON.DIR\DEBUG\CV.OBJ was found in the tracking log; source compilation required.
1>  No dependencies for output C:\OPENCV\OPENCV-2.2.0\BUILD_X64\MODULES\PYTHON\OPENCV_PYTHON.DIR\DEBUG\CV.OBJ were found in the tracking log; source compilation required.
1>  Environment Variables passed to tool:
1>    VS_UNICODE_OUTPUT=1740
1>  C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\bin\x86_amd64\link.exe /ERRORREPORT:PROMPT /OUT:"C:\OpenCV\OpenCV-2.2.0\build_x64\lib\Debug\cv.pyd" /INCREMENTAL /NOLOGO kernel32.lib user32.lib gdi32.lib winspool.lib shell32.lib ole32.lib oleaut32.lib uuid.lib comdlg32.lib advapi32.lib C:\Python27\libs\python27.lib ..\..\lib\Debug\opencv_legacy220d.lib ..\..\lib\Debug\opencv_contrib220d.lib ..\..\lib\Debug\opencv_video220d.lib ..\..\lib\Debug\opencv_ml220d.lib ..\..\lib\Debug\opencv_features2d220d.lib ..\..\lib\Debug\opencv_calib3d220d.lib ..\..\lib\Debug\opencv_objdetect220d.lib ..\..\lib\Debug\opencv_highgui220d.lib ..\..\lib\Debug\opencv_imgproc220d.lib ..\..\lib\Debug\opencv_flann220d.lib ..\..\lib\Debug\opencv_core220d.lib ..\..\3rdparty\lib\Debug\opencv_lapackd.lib ..\..\3rdparty\lib\Debug\zlibd.lib /MANIFEST /MANIFESTUAC:"level='asInvoker' uiAccess='false'" /manifest:embed /DEBUG /PDB:"C:/OpenCV/OpenCV-2.2.0/build_x64/lib/Debug/cv.pdb" /SUBSYSTEM:CONSOLE /TLBID:1 /DYNAMICBASE /NXCOMPAT /IMPLIB:"C:/OpenCV/OpenCV-2.2.0/build_x64/lib/Debug/cv.lib" /MACHINE:X64  /machine:x64 /DLL opencv_python.dir\Debug\cv.obj
1>  Tracking command:
1>  C:\Program Files (x86)\MSBuild\12.0\bin\Tracker.exe /a /d "C:\Program Files (x86)\MSBuild\12.0\bin\FileTracker.dll" /i C:\OpenCV\OpenCV-2.2.0\build_x64\modules\python\opencv_python.dir\Debug\opencv_python.tlog /r C:\OPENCV\OPENCV-2.2.0\BUILD_X64\MODULES\PYTHON\OPENCV_PYTHON.DIR\DEBUG\CV.OBJ /b MSBuildConsole_CancelEventbb5143d528e6432caa30ce3307b653b1  /c "C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\bin\x86_amd64\link.exe"  /ERRORREPORT:PROMPT /OUT:"C:\OpenCV\OpenCV-2.2.0\build_x64\lib\Debug\cv.pyd" /INCREMENTAL /NOLOGO kernel32.lib user32.lib gdi32.lib winspool.lib shell32.lib ole32.lib oleaut32.lib uuid.lib comdlg32.lib advapi32.lib C:\Python27\libs\python27.lib ..\..\lib\Debug\opencv_legacy220d.lib ..\..\lib\Debug\opencv_contrib220d.lib ..\..\lib\Debug\opencv_video220d.lib ..\..\lib\Debug\opencv_ml220d.lib ..\..\lib\Debug\opencv_features2d220d.lib ..\..\lib\Debug\opencv_calib3d220d.lib ..\..\lib\Debug\opencv_objdetect220d.lib ..\..\lib\Debug\opencv_highgui220d.lib ..\..\lib\Debug\opencv_imgproc220d.lib ..\..\lib\Debug\opencv_flann220d.lib ..\..\lib\Debug\opencv_core220d.lib ..\..\3rdparty\lib\Debug\opencv_lapackd.lib ..\..\3rdparty\lib\Debug\zlibd.lib /MANIFEST /MANIFESTUAC:"level='asInvoker' uiAccess='false'" /manifest:embed /DEBUG /PDB:"C:/OpenCV/OpenCV-2.2.0/build_x64/lib/Debug/cv.pdb" /SUBSYSTEM:CONSOLE /TLBID:1 /DYNAMICBASE /NXCOMPAT /IMPLIB:"C:/OpenCV/OpenCV-2.2.0/build_x64/lib/Debug/cv.lib" /MACHINE:X64  /machine:x64 /DLL opencv_python.dir\Debug\cv.obj
1>     Creating library C:/OpenCV/OpenCV-2.2.0/build_x64/lib/Debug/cv.lib and object C:/OpenCV/OpenCV-2.2.0/build_x64/lib/Debug/cv.exp
1>cv.obj : error LNK2019: unresolved external symbol __imp__invalid_parameter_noinfo_noreturn referenced in function "public: class cv::Rect_<int> & __cdecl std::vector<class cv::Rect_<int>,class std::allocator<class cv::Rect_<int> > >::operator[](unsigned __int64)" (??A?$vector@V?$Rect_@H@cv@@V?$allocator@V?$Rect_@H@cv@@@std@@@std@@QEAAAEAV?$Rect_@H@cv@@_K@Z)
1>C:\OpenCV\OpenCV-2.2.0\build_x64\lib\Debug\cv.pyd : fatal error LNK1120: 1 unresolved externals
1>  The command exited with code 1120.
1>Done executing task "Link" -- FAILED.
1>Done building target "Link" in project "opencv_python.vcxproj" -- FAILED.
1>
1>Build FAILED.
1>
1>Time Elapsed 00:00:01.06
========== Build: 0 succeeded, 1 failed, 18 up-to-date, 0 skipped ==========
